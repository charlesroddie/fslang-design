# F# RFC FS-NNNN - Collection builders

This suggestion has not been filed or approved in principle. Related suggestions: [#1086](https://github.com/fsharp/fslang-suggestions/issues/1086), [#625](https://github.com/fsharp/fslang-suggestions/issues/625).

- [ ] Suggestion
- [ ] Approved in principle
- [ ] Implementation
- [ ] Discussion

# Summary

`builder [ ... ]` constructs any collection type, using the syntax of list expressions. `builder` is an ordinary value whose type defines how to make the collection from its elements.

```fsharp
let xs = immarray [ 1; 2; 3 ] // ImmutableArray<int>
let ys = immarray [ 0; yield! xs; for i in 4 .. 6 do i * i ]
```

# Motivation

Only lists and arrays have their own construction syntax. Other collections are made by converting one of these, which allocates an intermediate collection, or by a computation expression builder, which receives elements one at a time and cannot know how many there will be. API authors therefore choose `list` for its syntax even where another collection is the better fit.

With collection builders:

- Any type can have construction syntax, including types the author does not own.
- The builder names the collection, so the type of an expression does not depend on its context.
- All elements arrive together, so a collection of known size can be constructed with a single allocation.

# Detailed design

## Defining a builder

A *collection builder* is a value whose type has at least one of these instance methods, either intrinsic or extension:

| Method | Argument | Suited to |
| --- | --- | --- |
| `OfFreshArray` | `'T[]` | collections that can use the array as their storage |
| `OfSpan` | `ReadOnlySpan<'T>` | collections that copy the elements |

```fsharp
type ImmArrayBuilder() =
    member _.OfFreshArray(items: 'T[]) : ImmutableArray<'T> =
        ImmutableCollectionsMarshal.AsImmutableArray(items)

type ImmListBuilder() =
    member _.OfSpan(items: ReadOnlySpan<'T>) : ImmutableList<'T> =
        ImmutableList.Create<'T>(items)

let immarray = ImmArrayBuilder()
let immlist = ImmListBuilder()
```

A builder can carry data, and can restrict the element type:

```fsharp
type HashSetBuilder<'T>(comparer: IEqualityComparer<'T>) =
    member _.OfFreshArray(items: 'T[]) : HashSet<'T> = HashSet<'T>(items, comparer)

let hashSet (comparer: IEqualityComparer<'T>) = HashSetBuilder<'T>(comparer)

let names = hashSet StringComparer.OrdinalIgnoreCase [ "a"; "A" ] // 1 element
```

FSharp.Core does not initially define any builders.

## Using a builder

Where `b` is a collection builder, `b [ body ]` is elaborated as:

- `b.OfFreshArray([| body |])` if `b` has an accessible `OfFreshArray` method;
- otherwise `b.OfSpan(span)`, where `span` is a `ReadOnlySpan<'T>` over the elements of `[| body |]`, and `'T` is taken from the parameter of `OfSpan`.

`body` is anything allowed in an array expression. The method is resolved by the usual rules, including overloads and type-directed conversions of elements:

```fsharp
let zs: ImmutableArray<int64> = immarray [ 1; 2 ]
```

`b` is evaluated before the elements, which are evaluated in order.

The compiler MUST pass `OfFreshArray` an array that nothing else references (except that an empty array may be shared), so the builder can take ownership of it. In particular, `b [ yield! xs ]` copies `xs` when `xs` is an array. The builder MUST NOT retain the storage behind the `OfSpan` argument.

When the number of elements is a compile-time constant, the compiler MAY put the storage for `OfSpan` on the stack, unless `b` or the result has a byref-like type and so could refer to it.

## Without a space

`b[ body ]` has the same meaning, with the precedence of high-precedence application:

```fsharp
let n = immarray[ 1; 2 ].Length
let total = add immarray[ 1 ] immarray[ 2; 3 ] // two arguments
```

If the type of `b` also has an `Item` property, the builder method takes precedence in `b[ i ]`. `b.[ i ]` always uses `Item`.

## What is not a builder application

`b [ ... ]` is a single syntactic element, like `b { ... }`: the brackets are not an argument of type `list`. The type of `b` must be known. These remain errors:

```fsharp
let source = [ 1; 2 ]
immarray source
immarray ([ 1; 2 ]) // like async ({ return 1 })
[ 1; 2 ] |> immarray
immarray [| 1; 2 |]
let f b = b [ 1; 2 ] // b is inferred to be a function, so f immarray is an error
```

## How this may interface with type-directed `[ ... ]`

This section is not part of the proposal. It shows that [#1086](https://github.com/fsharp/fslang-suggestions/issues/1086) could be built on collection builders.

A collection type could be linked to its default builder by a static member with a fixed name, which can be an extension:

```fsharp
type ImmutableArray<'T> with
    static member CollectionBuilder = immarray
```

Where the expected type `C` is known and is not `list`, `[ body ]` would mean `C.CollectionBuilder [ body ]`:

```fsharp
let xs: ImmutableArray<int> = [ 1; 2 ] // ImmutableArray<int>.CollectionBuilder [ 1; 2 ]
```

The link works for types the author does not own, and the usual scoping of extension members determines which builder is used.

A `ReadOnlySpan<'T>` parameter needs no builder: the compiler would choose how to construct the span.

# Changes to the F# spec

[Function Application Resolution](https://github.com/fsharp/fslang-spec/blob/main/spec/inference-procedures.md#function-application-resolution) has a step for `f { computation-expr }` where `f` is not a function. Add a parallel step:

> 4. If the assertion fails, `expr` has the form `[ body ]`, and `ty` has an accessible method `OfFreshArray` or `OfSpan`:
>
>     - If `ty` has `OfFreshArray`, process `.OfFreshArray([| body |])` followed by `projs` using _Expression-Qualified Lookup_ against `ty`.
>     - Otherwise do the same with `.OfSpan(span)`, where `span` is a `ReadOnlySpan` over the elements of `[| body |]`, with its element type taken from the parameter.

This step takes precedence over resolving `f[ body ]` as an item lookup.

# Drawbacks

- `b [ ... ]` looks like function application, but `b` cannot be piped to or passed as a function. F# 6 accepted the same resemblance in [`arr[0]`](https://github.com/fsharp/fslang-design/blob/main/FSharp-6.0/FS-1110-index-syntax.md), only to remove a dot.
- `b[ i ]` can now be a lookup or a construction, depending on the type of `b`.

# Alternatives

- **Type-directed `[ ... ]`** ([#1086](https://github.com/fsharp/fslang-suggestions/issues/1086)). The expression is shorter, but its type and cost depend on context, and it needs a type annotation where there is no context. It could be added later [on top of builders](#how-this-may-interface-with-type-directed---).
- **Computation expressions**, `immarray { ... }`. These work today, but receive elements one at a time, so they need a growing buffer or a builder that can count.
- **Functions marked with an attribute**, `immarray: 'T list -> ImmutableArray<'T>`, where the compiler removes the list. The function's meaning when piped to would differ from its cost when applied directly.
- **`CreateBuilder(n)`, `Add`, `MoveToImmutable`** as the builder contract. For `ImmutableArray` this was slower and allocated more than filling an array and wrapping it, at every size measured.
- **New brackets** for particular types, such as `[: ... :]`. These do not extend to user-defined types.

# Prior art

C# [collection expressions](https://learn.microsoft.com/dotnet/csharp/language-reference/proposals/csharp-12.0/collection-expressions) are target-typed. The collection type names its factory with `CollectionBuilderAttribute`, and the factory takes a `ReadOnlySpan<T>`. Differences from this proposal:

- The attribute belongs to the collection type, so it cannot be added to a type the author does not own.
- Data such as a comparer is passed inside the brackets, using the `with(...)` element of [C# 15](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-15.0/collection-expression-arguments.md). Here it belongs to the builder.
- A span must be copied, whereas `OfFreshArray` lets a collection use the array directly.

# Compatibility

* Is this a breaking change? Only for a type that has both an `Item` property and a method named `OfFreshArray` or `OfSpan`, where `b[ i ]` changes meaning.
* What happens when previous versions of the F# compiler encounter this design addition as source code? They report an error (FS0003, or FS0039 without the space).
* What happens when previous versions of the F# compiler encounter this design addition in compiled binaries? Builders and their uses compile to ordinary methods and calls.
* If this is a change or extension to FSharp.Core, what happens when previous versions of the F# compiler encounter this construct? N/A

# Interop

Other .NET languages see builders as ordinary objects, and can call their methods directly. A C# type with a suitable method is a builder in F#.

# Pragmatics

## Diagnostics

- An element of the wrong type is reported at that element.
- Applying a builder to something other than `[ ... ]` SHOULD say that a list expression is expected. The existing error is "This value is not a function and cannot be applied".

## Tooling

- Inside the brackets, tooling behaves as in an array expression.
- Tooltips on `b` show the builder value. Go To Definition on `b` goes to its definition.

Quotations contain the call to the builder method.

## Performance

Array expressions whose length is known before evaluating their elements allocate the array once, at its final length. `immarray [ a; b; c ]` therefore makes one allocation, which becomes the storage of the `ImmutableArray`. Other expressions collect the elements first, as array expressions do now.

Existing code is unaffected, apart from a method lookup when an expression that is not a function is applied to `[ ... ]`.

## Scaling

The same as for array expressions.

## Culture-aware formatting/parsing

N/A

# Unresolved questions

Are `OfFreshArray` and `OfSpan` the right method names?
