## Functors

A functor is any type with a `.map()` method that obeys these laws:

- Preservation of function composition while mapping:

```
fx.map(f).map(g) == fx.map(x => g(f(x)))
```

- `fx.map(id) == id(fx)` where `id` is some identity function (`const id = x => x;`)

## Monads

Any type that has an `of()` and a `chain()` method is a monad.

## Semi-groups

A semi-group is any type that has a `concat` method. JavaScript has a few built in semi-groups: `String` and `Array` for example. When we think of "combining" things, we should be thinking about semi-groups.

If a data structure is made up of semi-groups, it too is a semi-group.

## Monoids

A monoid is a semi-group that *also* has an `empty` value (a.k.a `identity`) which does not effect the value of a container when `concat`-ed. In the example of a `String` type, this is an empty string `""`.

```JS
var foo = "foo".concat(""); // "foo"
```

Monoids are associative `1 + (1 + 1) === (1 + 1) + 1`

Monoids are safe because they have this _empty_ starting value. Meaning we can use `reduce` etc.

## `fold()`

The idea of `fold`ing is to remove a value from a type. This can be removing a single value from a `Box` or summing all of the values in a `List`.

## Different types for different applications

- *Either* is for error handling
- *Task* is for side effects
- *List* is for non-determinism