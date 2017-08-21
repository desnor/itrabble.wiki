# Itrabble Methods

## Methods
* [Filter](#filter)
* [First](#first)
* [ForEach](#foreach)
* [Last](#last)
* [Map](#map)

## Helpers
* [Binary Callback](#binary-callback)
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
| _Function_ **[binaryCallback](#binary-callback)** | The callback for each item and (optional) index. |

```js
/**
*
* @type {GeneratorFunction}
* @param {binaryCallback} callback - The callback for each item and (optional) index.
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

### Map
Map each item through callback function, yielding result.

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[binaryCallback](#binary-callback)** | The callback for each item and (optional) index.|

```js
/**
*
* @type {GeneratorFunction}
* @param {binaryCallback} callback - The callback for each item and index.
* @yields {*} mappedItem - whatever the applied callback returns.
*
* Example to increment each item by 1
* itrabble([1,2,3]).map(x => x + 1)
* => yields 2, 3, 4
* Example to add item with index
* itrabble([1,2,3]).map((x, index) => x + index)
* => yields 1, 3, 5
* Example to return item as string
* itrabble([1,2,3]).map(x => String(x))
* => yields '1', '2', '3'
*/

function *map(callback) {
  let index = 0
  for (const item of this) {
    yield callback(item, index)
    index += 1
  }
}
```
***

### Binary Callback
Function that takes at least one, optionally two parameters

| Parameter | Description   | 
|-----------|---------------|
| _*_ **firstArg** | First argument. |
| _*_ **[secondArg]** | optional second argument. |


```js
/**
 * @function binaryCallback
 * @param {*} firstArg
 * @param {*} secondArg
 * @returns {*} result
 */
```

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