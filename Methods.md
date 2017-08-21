# Itrabble Methods

## Methods
* [Filter](#filter)
* [First](#first)
* [ForEach](#foreach)
* [Last](#last)

## Helpers
* [Predicate Function](#predicate-function)

****

### Filter
Filters items that return true from the given predicate function.

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[predicateFn](#predicate-function)** | function called for each item & (optional) index. |

```js
/**
*
* @type {GeneratorFunction}
* @param {predicateFn} predicateFn - function called for each item & (optional) index.
*
* Filter numbers greater than 1
* itrabble([1,2,3]).filter(x => x > 1) yields => 2, 3
*
* Filter numbers greater than 1 and index of less than two
* itrabble([1,2,3]).filter((x, index) => x > 1 && index < 2) yields => 2
*/
function *filter(predicateFn){
  let index = 0
  for (const item of this) {
    if (predicateFn(item, index++)) {
      yield item
    }
  }
}
```

### First
Get the first item from the provided iterable source
```js
/**
*
* @type {GeneratorFunction}
*
* Get the first item
* itrabble([1,2,3]).first()
* // => yields 1
*/
function *first() {
  for (const elm of this) {
    yield elm
    break
  }
}

```

### ForEach
Pass each item through callback function. Doesn't use return value of callback.

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **callback** | The callback for each item and (optional) index. |

```js
/**
*
* @type {GeneratorFunction}
* @param {Function} callback - The callback for each item and (optional) index.
*
* Example usage of forEach to log items with index
* itrabble([1,2,3]).forEach((x, index) => console.log(`${index}: ${x}`))
* logs:
* => 0: 1
* => 1: 2
* => 2: 3
* yields 1, 2, 3
*
*/
function *forEach(callback) {
  let index = 0
  for (const item of this) {
    callback(item, index++)
    yield item
  }
}
```

### Last
Get the last item. -- *WARNING: This will iterate through collection until it reaches the end, so do not use on an infinite sequence!*

```js
/**
 * @type {GeneratorFunction}
 *
 * @example - get the last item
 * itrabble([1,2,3]).last()
 * // => yields 3
 */
function *last() {
  let item
  for (item of this) {}
  yield item
}
```
***
### Predicate Function
Function to return true or false from given input.

| Parameter | Description   | 
|-----------|---------------|
| _...*_ **args** | The items passed to provided predicate function. |

```js
/**
 * @function predicateFn
 * @param {...*} args
 * @returns {Boolean} result
 */
```