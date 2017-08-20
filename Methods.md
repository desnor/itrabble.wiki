# Itrabble Methods

## (**Work In Progress**)

* [First](#first)

### First
Get the first item from the provided source
```js
/*
** @type GeneratorFunction
** @summary Returns an Iterator over a single value,
** being the first item from the called context.
** @returns type Iterator
**
** Example usage of first
** itrabble([1,2,3]).first()
** // => 1
*/
function *first() {
  for (const elm of this) {
    yield elm
    break
  }
}

```