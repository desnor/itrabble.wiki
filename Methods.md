# Itrabble Methods

## (**Work In Progress**)

* [First](#first)

### First
Get the first item from the provided iterable source
```js
/*
@type GeneratorFunction

Example usage of first
itrabble([1,2,3]).first()
=> 1
*/
function *first() {
  for (const elm of this) {
    yield elm
    break
  }
}

```