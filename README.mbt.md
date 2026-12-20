# FlyCloudC/symbol

A unique symbolic identifier providing O(1) equality, comparison, and hashing.

## Features

- `Symbol::of` creates symbols from strings 
- `Symbol::generate` creates unique new symbols
- `Symbol::to_string` returns the original string

## Example

```mbt check
///|
using @symbol {type Symbol}

///|
test {
  let names = ["a1", "a2", "", "中", "long name"]
  let symbols = [ for name in names => Symbol::of(name) ]
  assert_eq([ for s in symbols => s.to_string() ], names)

  symbols.push(Symbol::generate())
  symbols.push(Symbol::generate())

  for i, s1 in symbols {
    for j, s2 in symbols {
      assert_eq(i == j, s1 == s2)
    }
  }

  debug_inspect(
    symbols,
    content=(
      #|[
      #|  <Symbol: "a1">,
      #|  <Symbol: "a2">,
      #|  <Symbol: "">,
      #|  <Symbol: "中">,
      #|  <Symbol: "long name">,
      #|  <Symbol: "#{gensym 0}">,
      #|  <Symbol: "#{gensym 1}">,
      #|]
    ),
  )
}
```