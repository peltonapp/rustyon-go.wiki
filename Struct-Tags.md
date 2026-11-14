# Struct Tags

Struct fields are controlled with the `ron` struct tag, in the same style as `encoding/json`:

```go
Field Type `ron:"name,option,option"`
```

The name part is optional, so `ron:",omitempty"` keeps the default name.

## Default naming: snake_case

Without a tag, the RON field name is the `snake_case` form of the Go field name. That is the convention Rust uses, so Go structs match Rust structs without any tags.

| Go field | RON field |
| --- | --- |
| `Name` | `name` |
| `MaxHP` | `max_hp` |
| `HTTPServer` | `http_server` |
| `UserID` | `user_id` |
| `ABTest` | `ab_test` |
| `Vec2D` | `vec2_d` |
| `Field2` | `field2` |
| `ÜberCool` | `über_cool` |

The rule: an underscore goes before an upper case letter that follows a lower case letter or a digit, and before the last upper case letter of an acronym when a lower case letter follows it. All letters are then lower cased.

```go
type Stats struct {
    Name       string
    MaxHP      int
    HTTPServer string
    UserID     int
    Vec2D      int
    ABTest     bool
}
out, _ := rustyon.MarshalIndent(Stats{}, "", "    ")
fmt.Println(string(out))
```

```ron
(
    name: "",
    max_hp: 0,
    http_server: "",
    user_id: 0,
    vec2_d: 0,
    ab_test: false,
)
```

Unexported fields are ignored.

## Tag options

| Tag | Effect |
| --- | --- |
| `ron:"name"` | Use `name` as the RON field name. |
| `ron:",omitempty"` | Skip the field when encoding if it is empty: `false`, `0`, `""`, a nil pointer or interface, or a slice, map, array or string of length 0. Structs are never empty. |
| `ron:",omitzero"` | Skip the field when encoding if it is the zero value. If the type (or its pointer) has an `IsZero() bool` method, that method decides. |
| `ron:"-"` | Never encode or decode the field. |

`omitempty` and `omitzero` only affect encoding; they can be combined.

```go
// Range implements IsZero, which omitzero uses.
type Range struct{ Min, Max int }

func (r Range) IsZero() bool { return r.Min == 0 && r.Max == 0 }

type Item struct {
    ID       int      `ron:"id"`
    Kind     string   `ron:"type"`
    Note     string   `ron:",omitempty"`
    Tags     []string `ron:"labels,omitempty"`
    Parent   *int     `ron:",omitempty"`
    Range    Range    `ron:",omitzero"`
    Cache    []byte   `ron:"-"`
    internal int
}

out, _ := rustyon.Marshal(Item{ID: 1, Kind: "sword", Cache: []byte{1}, internal: 2})
fmt.Println(string(out))
// (id:1,type:"sword")

out, _ = rustyon.Marshal(Item{ID: 2, Note: "n", Tags: []string{"a"}, Range: Range{1, 5}})
fmt.Println(string(out))
// (id:2,type:"",note:"n",labels:["a"],range:(min:1,max:5))
```

### Names that need raw identifiers

A tag name may be a Rust keyword or contain `-`, `.` or `+`. Such names are written as raw identifiers when needed:

```go
out, _ := rustyon.Marshal(struct {
    A int `ron:"true"`
    B int `ron:"key-name"`
}{1, 2})
fmt.Println(string(out)) // (r#true:1,r#key-name:2)
```

A name like `type` is a plain identifier in RON and needs no prefix. A name that cannot be written even as a raw identifier (for example one with a space) makes `Marshal` fail with an [`*UnsupportedValueError`](Errors#unsupportedvalueerror).

## The `_` field: struct name and tuple structs

A blank field named `_` of type `struct{}` carries options for the whole struct:

```go
_ struct{} `ron:"Name,tuple"`
```

- **`Name`** sets the RON struct name. Without it the Go type name is used. Struct names are written only when `Encoder.SetStructNames(true)` is on and are never checked when decoding. [Enum variant](Enums) names do not come from this tag but from the registry.
- **`tuple`** encodes the struct as a tuple struct, `(a, b)` instead of `(a: a, b: b)`, with the exported fields in order.

The field takes no space (`struct{}` has size 0) and is ignored for encoding otherwise.

### Tuple structs

```go
type Point struct {
    _    struct{} `ron:",tuple"`
    X, Y float64
}
```

`Point{X: 1, Y: 2.5}` encodes as `(1.0, 2.5)`, or `Point(1.0, 2.5)` with struct names on. When decoding, a tuple struct accepts a tuple of exactly the right length. Any struct, tuple or not, can also decode from a tuple by position, from a struct by name and from a map with string keys.

### Newtypes

A tuple struct with exactly one field is a newtype, like Rust's `struct Meters(f64);`:

```go
type Meters struct {
    _     struct{} `ron:",tuple"`
    Value float64
}
```

It encodes as `(1.8)`. With `Encoder.SetUnwrapNewtypes(true)` it encodes as the plain inner value `1.8` and the output enables `unwrap_newtypes`. The decoder accepts both `(1.8)` and `1.8` regardless of extensions.

### Example

```go
type Player struct {
    _    struct{} `ron:"Hero"`
    Name string
    Pos  Point
    Size Meters
}

p := Player{Name: "Ferris", Pos: Point{X: 1, Y: 2.5}, Size: Meters{Value: 1.8}}

out, _ := rustyon.Marshal(p)
fmt.Println(string(out))
// (name:"Ferris",pos:(1.0,2.5),size:(1.8))

enc := rustyon.NewEncoder(os.Stdout)
enc.SetStructNames(true)
enc.Encode(p)
// Hero(name:"Ferris",pos:Point(1.0,2.5),size:Meters(1.8))

var back Player
rustyon.Unmarshal([]byte(`Hero(name: "F", pos: Point(3.0, 4.0), size: 2.0)`), &back)
fmt.Println(back.Pos.X, back.Pos.Y, back.Size.Value) // 3 4 2
```

A struct without any encodable fields encodes as `()`, or as a bare `Name` (a unit struct) with struct names on.

## Embedded structs

Fields of an embedded struct (or pointer to struct) without a tag name are promoted into the outer struct, as in `encoding/json`:

```go
type Base struct {
    ID    int
    Label string
}

type Entity struct {
    Base
    Label string // shadows Base.Label
    HP    int
}

out, _ := rustyon.Marshal(Entity{Base: Base{ID: 7, Label: "inner"}, Label: "outer", HP: 10})
fmt.Println(string(out)) // (id:7,label:"outer",hp:10)

var e Entity
rustyon.Unmarshal([]byte(`(id: 1, label: "x", hp: 3)`), &e)
fmt.Printf("%+v\n", e) // {Base:{ID:1 Label:} Label:x HP:3}
```

Rules:

- **Name conflicts** are resolved like `encoding/json`: the field at the shallowest embedding depth wins; at the same depth a tagged field beats untagged ones; any remaining tie hides the name completely.
- **Embedded pointers** are skipped while encoding when nil and allocated while decoding when one of their fields appears. An embedded pointer to an unexported struct type is ignored, because it cannot be allocated.
- **A tag name on an embedded field** turns it into a normal nested field: ``Base `ron:"base"` `` encodes as `base: (id: 1, label: "b")`.

```go
type A struct{ X, Y int }
type B struct {
    X int
    Z int `ron:"y"`
}
type Both struct {
    A
    B
}

out, _ := rustyon.Marshal(Both{A{1, 2}, B{3, 4}})
fmt.Println(string(out)) // (y:4)
```

Here `x` exists in both `A` and `B` at the same depth and is dropped; for `y`, the tagged `B.Z` beats the untagged `A.Y`.

## Decoding: exact, then case-insensitive

When decoding, each input field name is looked up exactly first. If that fails, it is matched case-insensitively against the RON names:

```go
var s struct {
    MaxHP int
    Name  string
}
rustyon.Unmarshal([]byte(`(Max_HP: 3, NAME: "x")`), &s)
fmt.Println(s.MaxHP, s.Name) // 3 x
```

Note that the comparison is against the RON name (`max_hp`), so `MaxHP` in the input, without the underscore, does not match. Fields that match nothing are ignored, unless the `Decoder` has [`DisallowUnknownFields`](Getting-Started#rejecting-unknown-fields) set.
