# Enums

Rust enums are sum types: a value is exactly one of several variants, and each variant can carry data.

```rust
enum Shape {
    Circle { radius: f64 },        // struct variant
    Rect(f64, f64),                // tuple variant
    Empty,                         // unit variant
    Label(String),                 // newtype variant
    Polygon { points: Vec<(i32, i32)> },
}
```

In RON these look like `Circle(radius: 1.5)`, `Rect(2.0, 3.0)`, `Empty` and `Label("hi")`. Go has no sum types, so rustyon models an enum as an **interface** and each variant as a **Go type that implements it**. A `Registry` maps between variant names and Go types.

## Defining and registering an enum

```go
type Shape interface{ isShape() }

type Circle struct{ Radius float64 } // struct variant
type Rect struct {                   // tuple variant
    _    struct{} `ron:",tuple"`
    W, H float64
}
type Empty struct{} // unit variant
type Label string   // newtype variant

// Polygon implements Shape with a pointer receiver.
type Polygon struct{ Points []Pt }

// Pt is the tuple (i32, i32).
type Pt struct {
    _    struct{} `ron:",tuple"`
    X, Y int
}

func (Circle) isShape()   {}
func (Rect) isShape()     {}
func (Empty) isShape()    {}
func (Label) isShape()    {}
func (*Polygon) isShape() {}

func init() {
    rustyon.RegisterEnum[Shape](
        rustyon.Variant[Circle]("Circle"),
        rustyon.Variant[Rect]("Rect"),
        rustyon.Variant[Empty]("Empty"),
        rustyon.Variant[Label]("Label"),
        rustyon.Variant[*Polygon]("Polygon"),
    )
}
```

The API:

| Function | Purpose |
| --- | --- |
| `Variant[T any](name string) VariantSpec` | Declares that Go type `T` is the variant called `name`. |
| `RegisterEnum[I any](variants ...VariantSpec)` | Registers interface `I` as an enum in `DefaultRegistry`. |
| `RegisterEnumIn[I any](r *Registry, variants ...VariantSpec)` | Same, into a specific registry. |
| `RegisterUnitEnum[T comparable](names map[T]string)` | Registers a type whose values are data-less variants (Go constants). |
| `RegisterUnitEnumIn[T comparable](r *Registry, names map[T]string)` | Same, into a specific registry. |
| `NewRegistry() *Registry` | Creates an empty registry. |
| `DefaultRegistry` | The registry used by `Marshal`, `Unmarshal` and by encoders and decoders without their own. |

Register once, typically in an `init` function. Registering the same interface again adds variants to it. A `Registry` is safe for concurrent use.

## Variant kinds

How a variant is written depends on its Go type:

| Go variant type | Rust variant | RON |
| --- | --- | --- |
| struct with no fields | unit variant | `Empty` |
| struct with the `tuple` option | tuple variant | `Rect(2.0, 3.0)` |
| struct with named fields | struct variant | `Circle(radius: 1.5)` |
| any other type (string, number, slice, map, ...) | newtype variant | `Label("hi")` |

Variant names always come from the registry, not from the Go type name or a `_` tag, and are written whether or not struct names are enabled.

```go
shapes := []Shape{
    Circle{Radius: 1.5},
    Rect{W: 2, H: 3},
    Empty{},
    Label("hi"),
    &Polygon{Points: []Pt{{X: 0, Y: 0}, {X: 1, Y: 1}}},
    nil,
}
out, _ := rustyon.MarshalIndent(shapes, "", "    ")
fmt.Println(string(out))

var back []Shape
rustyon.Unmarshal(out, &back)
for _, s := range back {
    fmt.Printf("%T\n", s)
}
```

Output:

```ron
[
    Circle(
        radius: 1.5,
    ),
    Rect(2.0, 3.0),
    Empty,
    Label("hi"),
    Polygon(
        points: [
            (0, 0),
            (1, 1),
        ],
    ),
    None,
]
```

```text
main.Circle
main.Rect
main.Empty
main.Label
*main.Polygon
<nil>
```

### Nil interfaces are None

A nil interface encodes as `None`, and `None` decodes into a nil interface. This makes an enum interface field behave like `Option<Shape>`.

### Pointer receiver variants

If the interface is implemented by a pointer receiver, register the pointer type: `Variant[*Polygon]("Polygon")`. Registering `Variant[Polygon]` panics because `Polygon` itself does not implement `Shape`. Decoding then stores a `*Polygon` in the interface. A nil `*Polygon` stored in the interface encodes as `None`.

## Accepted input forms

When decoding into a registered interface, the decoder takes the variant name from an identifier, a named tuple, a named struct or a string, then decodes the payload into the variant's Go type:

```go
for _, src := range []string{
    `Circle(radius: 1.0)`,
    `Circle((radius: 1.0))`,
    `Rect(1.0, 2.0)`,
    `Empty`,
    `Empty()`,
    `"Empty"`,
    `Label("x")`,
    `Some(Empty)`,
    `None`,
} {
    var s Shape
    rustyon.Unmarshal([]byte(src), &s)
    fmt.Printf("%-22s %#v\n", src, s)
}
```

```text
Circle(radius: 1.0)    main.Circle{Radius:1}
Circle((radius: 1.0))  main.Circle{Radius:1}
Rect(1.0, 2.0)         main.Rect{_:struct {}{}, W:1, H:2}
Empty                  main.Empty{}
Empty()                main.Empty{}
"Empty"                main.Empty{}
Label("x")             "x"
Some(Empty)            main.Empty{}
None                   <nil>
```

- `Circle((radius: 1.0))` is the explicit newtype form; `Circle(radius: 1.0)` is what the `unwrap_variant_newtypes` extension allows. Both are always accepted.
- A bare variant name decodes into a struct variant with all fields zero, so `Circle` alone gives `Circle{Radius: 0}`.
- `Some(v)` around a variant is unwrapped.

### Decoding into the concrete type

A registered variant type also works as a direct target, and encodes with its variant name even outside the interface:

```go
var c Circle
rustyon.Unmarshal([]byte(`Circle(radius: 4.0)`), &c)
out, _ := rustyon.Marshal(c)
fmt.Println(c.Radius, string(out)) // 4 Circle(radius:4.0)
```

## Unit enums on Go constants

Enums whose variants carry no data are often plain constants in Go. `RegisterUnitEnum` maps each value to a variant name. Values encode as bare identifiers and decode from identifiers or strings. Any comparable type works: integer types, string types and so on.

```go
type Difficulty int

const (
    Easy Difficulty = iota
    Normal
    Hard
)

func init() {
    rustyon.RegisterUnitEnum(map[Difficulty]string{
        Easy:   "Easy",
        Normal: "Normal",
        Hard:   "Hard",
    })
}

type Settings struct {
    Difficulty Difficulty
    PerLevel   map[Difficulty]int
}

var s Settings
rustyon.Unmarshal([]byte(`(difficulty: Hard, per_level: {Easy: 1, "Normal": 2})`), &s)
fmt.Println(s.Difficulty == Hard, s.PerLevel[Normal]) // true 2

out, _ := rustyon.Marshal(s)
fmt.Println(string(out)) // (difficulty:Hard,per_level:{Easy:1,Normal:2})

_, err := rustyon.Marshal(Difficulty(7))
fmt.Println(err)
// rustyon: unsupported value: value 7 of unit enum main.Difficulty has no registered name
```

Unit enums work as map keys, as shown. A slice of a unit enum based on `uint8` is a list of identifiers, not a byte string. Calling `RegisterUnitEnum` again for the same type replaces the previous names.

## Custom registries

`RegisterEnumIn` and `RegisterUnitEnumIn` register into a registry you create with `NewRegistry`. Pass it to an `Encoder` or `Decoder` with `SetRegistry`; see [Getting Started](Getting-Started#custom-registries). `Marshal`, `Unmarshal`, `ToValue` and `FromValue` always use `DefaultRegistry`.

## A type in several enums

One Go type can be a variant of several enums, possibly under different names. The name used for encoding depends on the static type the value is stored in:

- In a field or element whose type is a registered enum interface, that enum's name is used.
- Otherwise (a concrete field, `any`, a top level value) the type must have a single name across all enums it belongs to. If its names differ, it is not treated as a variant and encodes as a plain struct.

```go
type Pet interface{ isPet() }
type Animal interface{ isAnimal() }
type Dog struct{ Name string }

func (Dog) isPet()    {}
func (Dog) isAnimal() {}

reg := rustyon.NewRegistry()
rustyon.RegisterEnumIn[Pet](reg, rustyon.Variant[Dog]("Doggo"))
rustyon.RegisterEnumIn[Animal](reg, rustyon.Variant[Dog]("Dog"))

enc := rustyon.NewEncoder(os.Stdout)
enc.SetRegistry(reg)
enc.Encode(struct {
    P Pet
    A Animal
    X any
}{Dog{"a"}, Dog{"b"}, Dog{"c"}})
// (p:Doggo(name:"a"),a:Dog(name:"b"),x:(name:"c"))
```

## Errors

Decoding problems are reported as [`*UnmarshalTypeError`](Errors#unmarshaltypeerror):

```go
for _, src := range []string{`Triangle(1.0)`, `(radius: 1.0)`, `5`, `Circle(radius: "big")`} {
    var s Shape
    fmt.Println(rustyon.Unmarshal([]byte(src), &s))
}
var d Difficulty
fmt.Println(rustyon.Unmarshal([]byte(`Insane`), &d))
fmt.Println(rustyon.Unmarshal([]byte(`1`), &d))

var r fmt.Stringer
fmt.Println(rustyon.Unmarshal([]byte(`1`), &r))
```

```text
rustyon: cannot unmarshal tuple Triangle into Go value of type main.Shape: unknown variant "Triangle"
rustyon: cannot unmarshal struct into Go value of type main.Shape: expected an enum variant
rustyon: cannot unmarshal integer into Go value of type main.Shape: expected an enum variant
rustyon: cannot unmarshal string into Go value of type float64 at (Circle).radius
rustyon: cannot unmarshal identifier Insane into Go value of type main.Difficulty: unknown variant "Insane"
rustyon: cannot unmarshal integer into Go value of type main.Difficulty: expected a unit variant
rustyon: cannot unmarshal integer into Go value of type fmt.Stringer: interface type is not a registered enum
```

Inside a variant, the error path contains the variant name in parentheses, for example `shapes[0].(Circle).radius`.

Encoding a unit enum value without a registered name returns an [`*UnsupportedValueError`](Errors#unsupportedvalueerror), as shown above.

Registration mistakes are programming errors, so the `Register` functions panic:

| Mistake | Panic message |
| --- | --- |
| `I` is not an interface | `rustyon: RegisterEnum: main.Circle is not an interface type` |
| variant does not implement `I` (including a value type when only the pointer implements it) | `rustyon: RegisterEnum main.Shape: variant type main.Polygon does not implement it` |
| invalid variant name (empty, or characters not allowed even in a raw identifier) | `rustyon: RegisterEnum main.Shape: invalid variant name "bad name"` |
| two types with the same name | `rustyon: RegisterEnum main.Shape: duplicate variant name "X"` |
| one type with two names | `rustyon: RegisterEnum main.Shape: type main.Circle registered twice` |
| a variant that is itself an interface type | `... variant ... is an interface type` |
| a zero `VariantSpec{}` | `... zero VariantSpec` |
| `RegisterUnitEnum` with an invalid or duplicate name | `rustyon: RegisterUnitEnum main.Difficulty: duplicate variant name "A"` |

Variant names may be any valid raw identifier, so names such as `true` or `my-variant` work and are written as `r#true` or `r#my-variant`.
