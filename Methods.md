# Itrabble Methods

## (**Work In Progress**)

* [First](#first)

### First
Get the first item from the provided source
```js
/*
** @type GeneratorFunction
** @summary Returns an Iterator with a single value, being the first item from the called context.
** @returns type Iterator
*/
function *first() {
  for (const elm of this) {
    yield elm
    break
  }
}

```