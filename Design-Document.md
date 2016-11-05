# Type System

Catacomb has a type system based on *castability*. `a` may be *castable to* `b` depending on the types.

## Kinds of Types

When executing, Catacomb automatically infers all types. But there exists a notation for specifying types:

 * `A`: *Single* types. Has a name, and 0 or more *supertypes*. Technically a subset of the polymorphic types; and they may be represented as the same kind.
 * `(A B C ... Z)`: *Polymorphic* types. Is named, and takes 0 or more *type parameters*. Also has 0 or more *supertypes*.
 * `{ A1 ... Z1 -- A2 ... Z2 }`: *Function* types. The function accepts `A1 ... Z1` on the stack, and produces `A2 ... Z2` on the stack. The `Z`s indicates the topmost value.
 * `A1 ... Z1 ? A2 ... Z2`: *Choice* types. Indicates that EITHER `A1 ... Z1` OR `A2 ... Z2` is currently on the stack. This type is tagged such that it is always known by the interpreter (or compiler) which types are on the stack.
 * `[A ... Z]`: *Tuple* types. Groups a finite amount of types into one group on the stack.
 * `*A`: *Repetition* types. Indicates 0 or more types castable to `A` in sequence on the stack.
 * `'A`: *Variable* types. Used to indicate that multiple variables in another composite type must be of the same type. Has a *type group*, which gives it one *supertype*.

Function, tuple, and choice types are collectively known as *container types*.

## Castability

For `a` to be castable to `b`, the rules have to apply for the following kinds of types:
 * Single/Polymorphic types:
     * If `a` is a subtype of `b`, and `b` is a subtype of `c`, then `a` is castable to `c`.
 * Polymorphic types:
     * If `(a 'T)` is a subtype of `(b 'T)`, then `(a c)` is castable to `(b c)`.
     * If `(a 'T)` is a subtype of `(b 'T d)`, then `(a c)` is castable to `(b c d)`.
 * Function types:
     * if `a` is a subtype of `b`, `{a -- c}` is castable to `{b -- c}`.
     * `{a -- b}` is castable to `{c a -- c b}`. This is valid because the function cannot interact with `c`, so if you'd pass it in a `c` on the stack, it would return the `c` unmodified.
 * Choice types:
     * Two choice types are castable if they have the same number of elements, and each element is castable.
 * Tuple types:
     * Two tuple types are castable if they have the same number of elements, and each element is castable.
 * Repetition types:
     * `*a` is castable to ` `, or `a`, or `a a`, or `a a a`, or...
 * Variable types:
     * If `'A` and `'B` have the same type group, then they are castable to one another.
     * `'A` and `'B` are castable if their supertypes are castable.


## Boundedness

Types may or may not be *bounded*. A bounded type produces a finite amount of values on the stack. In addition, a bounded type is unambiguous.

 * Single, polymorphic, and variable types are automatically bounded.
 * Bounded container types must have all bounded elements.
 * A repetition type is bounded only if it is contained as the sole repetition type in another container type.
 * A variable type is bounded if a variable type with the same type group occurs in another container type, or the left-hand side of this function type.

Some examples:
 * `{*a -- b}` is not bounded, because `*a` could be a potentially infinite series of values. `{{ -- *a} -- b}` is bounded, because if `{ -- *a}` is bounded, `*a` must be finite.
 * `{{ -- *a *b} -- b}` is not bounded, because `*a` and `*b` are in the same container type together, and are not bound anywhere else; this is ambiguous if `a` and `b` are castable types.

## Concreteness

Only concrete values will actually be found on the stack when executing Catacomb. A *concrete type* is:
 * A container type with all concrete elements.
 * A single or polymorphic type that is *primitive*, and has all concrete type parameters. Primitive types cannot be created by the user.
 * A single or polymorphic type that has one (AND ONLY ONE) concrete supertype.
 * A variable type that has a concrete supertype, or is bounded.
 * A repetition type that has all concrete members, and is bounded.

An *abstract type* is a type that is not concrete.

# The Type Graph

Here are some pre-defined simple and polymorphic types.

Note the naming conventions: Any pluralized type name is probably abstract, for instance.

## Abstract Types

| Type | Supertypes | Description |
|---|---|---|
| `any` | | The de-facto root of the Catacomb type graph. All types are castable to `any`. |
| `sorts` | `any` | Any type that can be compared among each other, using words like `<`, `<=`, etc. |
| `nums` | `sorts` | Any numeric type. |
| `ints` | `nums` | Any integernal number type. |
| `reals` | `nums` | Any real-valued number type. |
| `$s 'K 'V` | `any` | Any type that is a map of keys (`'K`) to values (`'V`). The `$` is shorthand in Catacomb for maps; you'll see it preceding a lot of map-specific words. |
| `maps 'K 'V` | `$s 'K 'V` | Any map type that is growable; that is, has a size that can grow or shrink to accommodate elements. |
| `arrays 'T` | `$s int 'T`, `ipipes 'T` | Any fixed-size sequential container, indexed by an `int`. |
| `lists 'T` | `arrays int 'T`, `maps int 'T`, `iopipes 'T` | Any growable sequential container. |
| `pipes 'T` | `any` | Any stream type. |
| `ipipes 'T` | `pipes 'T` | Any stream that can be read from using the `,` family of operators. |
| `opipes 'T` | `pipes 'T` | Any stream that can be written to by using the `.` family of operators. |
| `iopipes 'T` | `ipipes 'T`, `opipes 'T` | A combination input/output stream. |
| `files` | `pipes char` | Any file. A file is a stream with special operations. |
| `ifiles` | `ipipes char` | Any file you can read from. |
| `ofiles` | `opipes char` | Any file you can write to. |
| `iofiles` | `iopipes char` | Any read/write file. |
| `&s 'T` | `any` | Any type where a `refs 'T` can be obtained, pointing to the values within. The `&` is shorthand in Catacomb for references; you'll see it preceding a lot of reference-specific words. |
| `refs 'T` | `&s 'T` | Any type that is a reference; that is, a pointer type. |

## Concrete Types

| Type | Supertypes | Description |
|---|---|---|
| `int` | `ints` | A signed integer type of the most optimal width for computation. |
| `uint` | `ints` | An unsigned version of `int`. |
| `short` | `ints` | A signed integer type with the minimum possible width usable for computation. Usually a byte long. |
| `ushort` | `ints` | An unsigned version of `short`. |
| `long` | `ints` | A signed integer type with the maximum possible width usable for computation. |
| `ulong` | `ints` | An unsigned version of `long`. |
| `char` | `ints` | A character of the default character encoding. Might not be one byte long in all encodings! Considered unsigned. |
| `byte` | `ints` | An unsigned, 1-byte-long integer type. |
| `float` | `reals` | A single-precision floating-point number. |
| `double` | `reals` | A double-precision floating-point number. |
| `str` | `arrays char`, `sorts`, `&s char` | A string, which is an array of characters. |
| `array 'T` | `arrays 'T`, `&s 'T` | A fixed-length, sequential array type. |
| `list 'T` | `lists 'T`, `&s 'T` | A linked list type. |
| `vector 'T` | `lists 'T`, `&s 'T` | A growable, sequential array type. |
| `map 'K 'V` | `maps 'K 'V`, `&s ['K 'V]` | A hash map type. |
| `treemap 'K 'V` | `maps 'K 'V`, `&s ['K 'V]` | A tree map type. |
| `set 'T` | `maps 'T []`, `&s 'T` | A set type. |
| `ifile` | `ifiles` | A file handle that can be read from. |
| `ofile` | `ofiles` | A file handle that can be written to. |
| `iofile` | `iofiles` | A read/write file handle. |
| `ref 'T` | `refs 'T` | A pointer to a value of `'T`. The source of many a memory-unsafe operation! |
| `func` | `any` | Any function type whatsoever. This type is special in that all function types are castable to this type. |
| `typeid` | `any` | A type ID. Used in reflection. |
| `typegroup` | `any` | A type group for variable types. Used in reflection. |

# Function Composition

The composition of two functions, in the form `x y`, means that you will call `x` and then `y`. The resulting type of the function `{ x y }` will be based on the following rules:

| `x` | `y` | `{x y}` |
|---|---|---|
| `{-- a}` | `{-- b}` | `{-- a b}` |
| `{-- a}` | `{a -- b}` | `{-- b}` |
| `{a -- b}` | `{b -- c}` | `{a -- c}` |
| `{a -- b}` | `{c b -- d}` | `{c a -- d}` |
| `{a b -- c}` | `{d c -- e}` | `{d a b -- e}` |
| `{a b c -- d e}` | `{f d e -- g}` | `{f a b c -- g}` |

When unifying types, `a` matches `b` if `a` is castable to `b`. A type error occurs if:
 * There is no signature that represents the unification of types.
 * There is more than one possible signature that could unify all the types.
 * An abstract type occurs in the right-hand side of the composition.

# Grammar

Here is Catacomb's grammar, roughly:

```
whitespace: "[ \n\t\v]" (discard)
word: "[^ \n\t\v\{\}\(\)\[\]\"]+"
string: "\"[^\"]*\""

comment_part: word | comment | '[' | ']' | '{' | '}' | '"'
comment: '(' comment_part* ')'

expr: word | string | comment | '{' expr '}' | '[' expr ']' | expr*
```

# Execution

A Catacomb program is zero or more `expr`s. The Catacomb interpreter maintains a stack of functions called the *compile stack*. When it reaches the end of the parse unit (either EOF, `}`, `]`, etc), it composes all these together to form a new function. It executes the function at the topmost level after type checking.

 * `word`s are looked up in the dictionary, and the found definition is pushed on the compile stack. Word lookup is case-**in**sensitive.
 * If the `word` looks like a number (that is, it conforms to the regex `([0-9]*(.[0-9]+)?)|([0-9]+(.[0-9]*)?)`), it is instead pushed onto the compile stack as a function that returns the number (that is, a number is of type `{ -- int}` or `{ -- double}`). Numbers with `.`s in them are pushes as `double`s, and ones without as `int`s.
 * There are a few special prefix characters in words, like `:`, which defines a new dictionary entry based on the next characters.
 * `string`s are pushed as strings (that is, `{ -- str}`).
 * Comments are ignored. They may nest. Optionally, comments may be parsed for see if they contain *documentation signatures*, aka *docsigs*.
 * Expressions in `{}`s are function constants. Parsing goes "into" the function, adding functions to a new compile stack until the matching `}` is found. It is then composed, type-checked, and pushed onto the stack as a function.
 * `[]`s are like `{}`s, but instead of being pushed as a function, they are executed immediately, before the enclosing function is done executing. This implies that a Catacomb compiler must also interpret the language. Words exist for manipulating the compile stack, like `>CS` and `CS>`. Note that `[]`s are type-checked before they are executed.
 * `expr`s in sequence are pushed to the compile stack in sequence.

## Docsig Format

Docsigs describe the function signature of a word. They begin with the word to be described, ending with a colon. It is then followed with the pre- and post-conditions of the stack, separated with a `--`. It then has zero or more *type group specifiers*, separated by `;`s. Finally, the whole docsig is ended with a `.`, and anything after the `.` is the comment section of the docsig.

Here is an example docsig:

```
( list: 'A {'B -- *'C} -- (list 'C); *any 'A 'B. Creates a list based on all the elements the function returns. )
```

This docsig is describing the word `list`. It is a function that takes one `'A` and one `{'B -- *'C}`, and produces a `(list 'C)`. `'A` and `'B` are specified to be of the same type group, with supertype `*any`. Finally, `Creates a list based on all the elements the function returns.` describes what the word does.

# Examples

```
( hello: --. No documentation needed. )
{ "Hello, World!" . } :hello
```

```
( sq: 'A -- 'A; ints 'A. Squares a number. )
{ dup * } :sq
```

```
( mean: (arrays int) -- int. Finds the mean of an array. )
{ dup size swap 0 {+} fold / } :mean
```

```
( fact: 'A -- 'A; ints 'A. The factorial function. )
{ {} array4 1 {*} fold } :fact
```