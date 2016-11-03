# Type System

Types are either *primitive* or *derived*. The user cannot define primitive types; only derived types.

A type can have zero or more *supertypes*.

Types are either *abstract* or *concrete*. A concrete type is a type that has either:
 1. Primitive status, or
 2. A concrete supertype.

All other types are abstract. Derived types can have zero or one concrete supertypes only.

Type A *is castable to* type B if:
 1. A and B are the same type, or
 2. A has a supertype that is castable to B.

## Kinds of Types

When executing, Catacomb automatically infers all types. But there exists a notation for specifying types:

 * `name`: *Single* types.
 * `(name 'A 'B 'C ... 'Z)`: *Polymorphic* types. Takes 1 or more *type parameters*.
 * `{ 'A1 ... 'Z1 -- 'A2 ... 'Z2 }`: *Function* types. The function accepts `'A1 ... 'Z1` on the stack, and produces `'A2 ... 'Z2` on the stack. The `'Z`s indicates the topmost value.
 * `'A1 ... 'Z1 ? 'A2 ... 'Z2`: *Choice* types. Indicates that EITHER `'A1 ... 'Z1` OR `'A2 ... 'Z2` is currently on the stack. This type is tagged such that it is always known by the interpreter (or compiler) which types are on the stack.
 * `['A ... 'Z]`: *Tuple* types. Groups a finite amount of types into one group on the stack.
 * `*'A`: *Repetition* types. Indicates 0 or more types castable to `'A` in sequence on the stack.

Function, tuple, and choice types are collectively known as *container types*.

Some examples of castability:
 * If `a` is a subtype of `b`, and `b` is a subtype of `c`, then `a` is castable to `c`.
 * If `(a 'T)` is a subtype of `(b 'T)`, then `(a int)` is castable to `(b int)`.
 * If `(a 'T)` is a subtype of `(b 'T c)`, then `(a int)` is castable to `(b int c)`.
 * if `a` is a subtype of `b`, `{a -- int}` is castable to `{b -- int}`.
 * `{a -- b}` is castable to `{c a -- c b}`. This is valid because the function cannot interact with `c`, so if you'd pass it in a `c` on the stack, it would return the `c` unmodified.
 * `*a` is castable to ` `, or `a`, or `a a`, or `a a a`, or...

## Bounded Types

To be a valid type when inside a container type, it must be *bounded*. A bounded type produces a finite amount of values on the stack. In addition, a bounded type must be unambiguous.

 * Single and polymorphic types are automatically bounded.
 * Bounded container types must have all bounded elements.
 * A repetition type is bounded only if it is contained as the sole repetition type in another container type.

Some examples:
 * `{*a -- b}` is not bounded, because `*a` could be a potentially infinite series of values. `{{ -- *a} -- b}` is bounded, because if `{ -- *a}` is bounded, `*a` must be finite.
 * `{{ -- *a *b} -- b}` is not bounded, because `*a` and `*b` are in the same container type together, and are not bound anywhere else; this is ambiguous if `a` and `b` are castable types.

## Composition

The composition of two functions, in the form `x y`, means that you will call `x` and then `y`. The resulting type of the function `{ x y }` will be based on the following rules:

| `x` | `y` | `{x y}` |
|---|---|---|
| `{-- a}` | `{-- b}` | `{-- a b}` |
| `{-- a}` | `{a -- b}` | `{-- b}` |
| `{a -- b}` | `{b -- c}` | `{a -- c}` |
| `{a -- b}` | `{c b -- d}` | `{c a -- d}` |
| `{a b -- c}` | `{d c -- e}` | `{d a b -- e}` |

When matching types together, `a` matches `b` if `a` is castable to `b`. Two functions whose composition type cannot be found results in a type error.

# Grammar

Here is Catacomb's grammar, roughly:

```
whitespace: "[ \n\t\v]" (discard)
word: "[^ \n\t\v\{\}\(\)\[\]\"]+"
string: "\"[^\"]*\""

comment_part: word | comment | '[' | ']' | '{' | '}' | '"'
comment: '(' comment_part* ')'

expr: word | string | comment | '[' expr ']' | '{' expr '}' | expr*
```

