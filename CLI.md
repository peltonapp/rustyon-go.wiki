# CLI

The `rustyon` command formats, validates and converts RON files.

## Install

```sh
go install github.com/peltonapp/rustyon-go/cmd/rustyon@latest
```

## Usage

```text
rustyon <command> [flags] [file ...]
```

| Command | Purpose |
| --- | --- |
| `fmt` | format RON files, keeping comments |
| `validate` | check that RON files are well formed |
| `to-json` | convert RON to JSON |
| `from-json` | convert JSON to RON |
| `version` | print the version |
| `help` | print the usage text |

Without file arguments, every command reads from standard input (shown as `<stdin>` in messages). Run `rustyon <command> -h` for the flags of a command. Flags come before the file names.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | success, including `-h` and `help` |
| `1` | an error: invalid input, a failed conversion, or a file that cannot be read or written |
| `2` | usage error: no command, an unknown command, an unknown flag, `fmt -w` without files, or more than one file for `to-json` / `from-json` |

## fmt

```text
rustyon fmt [-w] [-l] [-indent str] [file ...]
```

Formats each input with the [Formatter](Formatter) and writes the result to standard output.

| Flag | Default | Effect |
| --- | --- | --- |
| `-w` | off | Write the result back to the file instead of standard output. Files that are already formatted are not touched; the file mode is kept. Requires file arguments. |
| `-l` | off | List the names of inputs whose formatting differs, instead of printing the formatted text. |
| `-indent str` | four spaces | Indentation for each nesting level. |

`-w` and `-l` can be combined to rewrite files and list the ones that changed. Inputs with syntax errors are reported on standard error as `name: error` and the remaining inputs are still processed; the exit code is then 1. A file that cannot be read stops the command before any output.

Given `config.ron`:

```ron
// window settings
(title:"Demo", // shown in the title bar
size:(800,600), fps: Some(60))
```

```sh
$ rustyon fmt config.ron
// window settings
(
    title: "Demo", // shown in the title bar
    size: (800, 600),
    fps: Some(60),
)
```

```sh
$ rustyon fmt -l config.ron broken.ron
config.ron
broken.ron: rustyon: syntax error at 2:1: expected ',' or ')', found end of input
$ echo $?
1
```

```sh
rustyon fmt -w config.ron          # format in place
rustyon fmt -w -l *.ron            # format in place and list changed files
rustyon fmt -indent "	" config.ron  # indent with tabs
```

## validate

```text
rustyon validate [-q] [file ...]
```

Parses each input and prints `name: ok` on standard output for valid ones. Errors go to standard error as `name: error`, with the line and column. The exit code is 1 if any input is invalid.

| Flag | Default | Effect |
| --- | --- | --- |
| `-q` | off | Only report errors; print nothing for valid inputs. |

```sh
$ rustyon validate config.ron broken.ron
config.ron: ok
broken.ron: rustyon: syntax error at 2:1: expected ',' or ')', found end of input
$ echo $?
1

$ echo '[1, 2]' | rustyon validate
<stdin>: ok
```

`validate` checks syntax only. It does not check a document against any Go or Rust type.

## to-json

```text
rustyon to-json [-indent str] [file]
```

Converts one RON document to JSON with [`ronjson.ToJSON`](JSON-Conversion) and prints it followed by a newline. Takes at most one file.

| Flag | Default | Effect |
| --- | --- | --- |
| `-indent str` | two spaces | Indentation; an empty string gives compact output. |

```sh
$ rustyon to-json config.ron
{
  "title": "Demo",
  "size": [
    800,
    600
  ],
  "fps": 60
}

$ rustyon to-json -indent "" config.ron
{"title":"Demo","size":[800,600],"fps":60}
```

Values JSON cannot represent fail with exit code 1:

```sh
$ echo 'NaN' | rustyon to-json
rustyon: <stdin>: ronjson: NaN cannot be represented in JSON
```

## from-json

```text
rustyon from-json [-structs] [-indent str] [file]
```

Converts one JSON document to RON with [`ronjson.FromJSON`](JSON-Conversion) and prints it followed by a newline. Takes at most one file.

| Flag | Default | Effect |
| --- | --- | --- |
| `-structs` | off | Write JSON objects whose keys are all valid identifiers as RON structs `(key: value)` instead of maps `{"key": value}`. |
| `-indent str` | four spaces | Indentation; an empty string gives compact output. |

```sh
$ echo '{"name": "Ferris", "max_hp": 100, "tags": ["crab"], "pet": null}' | rustyon from-json -structs
(
    name: "Ferris",
    max_hp: 100,
    tags: [
        "crab",
    ],
    pet: None,
)

$ echo '{"name": "Ferris", "the key": 1}' | rustyon from-json -structs -indent ""
{"name":"Ferris","the key":1}
```

In the last example `"the key"` is not an identifier, so the object stays a map even with `-structs`.

## version and help

```sh
rustyon version     # also: -version, --version
rustyon help        # also: -h, -help, --help
```

`version` prints `rustyon` followed by the release version, or the module version from the build information, or `(devel)`.

## Using it in CI

```sh
# Fail the build when a file is not formatted or invalid.
test -z "$(rustyon fmt -l configs/*.ron)"
rustyon validate -q configs/*.ron
```

`fmt -l` exits with 0 even when files need formatting, so check its output, as above.
