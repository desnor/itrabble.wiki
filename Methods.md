# Itrabble Methods

## Enumerable Methods
* [Each Chunk](#each-chunk)
* [Filter](#filter)
* [First](#first)
* [ForEach](#foreach)
* [Last](#last)
* [Map](#map)
* [Reduce](#reduce)
* [Reject](#reject)
* [Scan](#scan)
* [Seq](#seq)
* [Skip](#skip)
* [Skip Until](#skip-until)
* [Skip While](#skip-while)
* [Take](#take)
* [Take Until](#take-until)
* [Take While](#take-while)
* [Zip](#zip)
* [Zip All](#zip-all)
* [Zip With](#zip-with)

## Invocation Methods
* [To Array](#to-array)
* [To Map](#to-map)
* [To Set](#to-set)

## Helpers
* [Binary Callback](#binary-callback)
* [Variadic Callback](#variadic-callback)
* [Map Format Function](#map-format-function)
* [Predicate Function](#predicate-function)

****

### Each Chunk
Passes each _n_ length chunk of items through callback function. If collection doesn't divide evenly into _n_ items, the final chunk will contain remaining items. Doesn't use return value of callback.

| Parameter | Description   | 
|-----------|---------------|
| _Number_ **n** | The number of items per chunk. Must be at least 1. |
| _Function_ **[variadicCallback](#variadic-callback)** | The callback which receives all _n_ items in chunk |

```js
/**
 * Passes each {n} length chunk of items through callback function. If collection
 * doesn't divide evenly into {n} items, the final chunk will contain remaining items.
 * Doesn't use return value of callback.
 *
 * @generator eachChunk
 * @param {Number} n - The number of items per chunk.
 * @param {variadicCallback} callback - The callback which receives all {n} items in chunk.
 * @yields {*} item - the next item from the collection.
 * @throws {RangeError} If _n_ value is less than 1.
 *
 * @example <caption>Example usage of eachChunk to log items</caption>
 * itrabble([1,2,3,4,5]).eachChunk(3, (...nums) => console.log(...nums))
 * // logs:
 * // => 1, 2, 3
 * // => 4, 5
 * // and yields 1, 2, 3, 4, 5
 */
function *eachChunk(n, callback) {
  if (n < 1) throw new RangeError(`Chunk size must be at least 1: ${n} given`)

  let chunk = []
  for (const item of this) {
    chunk.push(item)
    if (chunk.length === n) {
      callback(...chunk)
      chunk = []
    }
    yield item
  }
  if (chunk.length > 0) callback(...chunk)
}
```

### Filter
Filters items that return true from the given predicate function. Opposite of [reject](#reject)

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
* Example to get the first item
* itrabble([1,2,3]).first()
* => yields 1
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
* Log items with index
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
* Get the last item
* itrabble([1,2,3]).last()
* => yields 3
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
* Increment each item by 1
* itrabble([1,2,3]).map(x => x + 1)
* => yields 2, 3, 4
*
* Add item with index
* itrabble([1,2,3]).map((x, index) => x + index)
* => yields 1, 3, 5
*
* Transform item into string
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
### Reduce
Reduce iterable collection into single yielded result.

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[binaryCallback](#binary-callback)** | Callback for memo and item.|
| _*_ **memo** | Initial value of memo.|

```js
/**
*
* @type {GeneratorFunction}
* @param {binaryCallback} callback - Callback for memo and item.
* @param {*} memo - initial value of memo
* @yields {*} memo - the accumulated result of passing memo and each item
* to callback.
*
* Sum items
* itrabble([1,2,3]).reduce((sum, item) => sum + item, 0)
* => yields 6
*
* Join items into one string
* itrabble(['a','b','c']).reduce((string, item) => string.concat(item), '')
* => yields 'abc'
*
* Filter and map items
* itrabble([1,2,3]).reduce((memo, item) => item > 1 ? memo.concat([ item ** 3 ]) : memo, [])
* => yields [ 8, 27 ]
*/

function *reduce(callback, memo) {
  for (const item of this) {
    memo = callback(memo, item)
  }
  yield memo
}
```

### Reject
Filters items that return false from the given predicate function. Opposite of [filter](#filter)

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[predicateFn](#predicate-function)** | function called for each item & (optional) index. |

```js
/**
*
* @type {GeneratorFunction}
* @param {predicateFn} predicateFn - function called for each item & (optional) index.
*
* Reject items less than 2
* itrabble([1,2,3]).reject(item => item < 2)
* yields => 2, 3
*
* Reject items that equal 1 or have index of 2
* itrabble([1,2,3]).reject((item, index) => item === 1 || index === 2)
* yields => 2
*/

function *reject(callback) {
  let index = 0
  for (const item of this) {
    if (!callback(item, index++)) {
      yield item
    }
  }
}
```
### Scan
Reduce iterable collection into single result, yielding each iteration.

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[binaryCallback](#binary-callback)** | Callback for memo and item.|
| _*_ **memo** | Initial value of memo.|

```js
**
 * Reduces iterable collection into single result, yielding each iteration.
 *
 * @generator scan
 * @param {binaryCallback} callback - Callback for memo and item.
 * @param {*} memo - initial value of memo
 * @yields {*} memo - the accumulated result of passing memo and each item
 * to callback.
 *
 * @example <caption>scan to sum items</caption>
 * itrabble([1,2,3]).scan((sum, item) => sum + item, 0)
 * // => 1, 3, 6
 * @example <caption>scan to join items into one string</caption>
 * itrabble(['a','b','c']).scan((string, item) => string.concat(item), '')
 * // => 'a', 'ab', 'abc'
 * @example <caption>scan to filter and map items</caption>
 * itrabble([1,2,3]).scan((memo, item) => {
 *  return item > 1 ? memo.concat([ item ** 3 ]) : memo
 * }, [])
 * // => [], [8], [8, 27]
 */

function *scan(callback, memo) {
  for (const item of this) {
    memo = callback(memo, item)
    yield memo
  }
}
```

### Seq
Yields items in given sequence, with optional starting offset.

| Parameter | Description   | 
|-----------|---------------|
| _Number_ **n** | Number of sequence. |
| _Number_ **[offset=0]** | Optional offset index from which to start sequence. Defaults to zero|

```js
/**
* @type {GeneratorFunction}
* @param {number} n - number of sequence (ie. every nth item).
* @param {number} [offset=0] - optional offset index from which to start sequence.
*
* Sequence every 2nd item
* itrabble([1,2,3,4,5]).seq(2)
* => yields 1, 3, 5
*
* Sequence every 2nd item, offset by 1
* itrabble([1,2,3,4,5]).seq(2, 1)
* => yields 2, 4
*
* Sequence every 3rd item
* itrabble([1,2,3,4,5]).seq(3)
* => yields 1, 4
*/

function *seq(n, offset=0) {
  let index = 0
  for (const item of this) {
    if (index % n === offset) yield item
    index += 1
  }
}

```

### Skip
Skips given number of items, yielding each thereafter.

| Parameter | Description   | 
|-----------|---------------|
| _Number_ **count** | Number of items to skip. |

```js
/**
*
* @type {GeneratorFunction}
* @param {Number} count - number of items to skip from start.
*
* Skip the first item
* itrabble([1,2,3,4,5]).skip(1)
* => yields 2, 3, 4, 5
*
* Skip the first two items
* itrabble([1,2,3,4,5]).skip(2)
* => yields 3, 4, 5
*/
function *skip(count) {
  for (const item of this) {
    if (count-- > 0) continue
    yield item
  }
}

```


### Skip Until
Skips items until predicateFn first returns true, yielding each thereafter. Inverse of [take until](#take-until).

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[predicateFn](#predicate-function)** | function called with each item. |

```js
/**
* 
* @type {GeneratorFunction}
* @param {predicateFn} predicateFn - function to apply each item to.
*
* Skip until an item is greater than 3
* itrabble([1,2,3,4,5,4,3,2,1]).skipUntil(item => item > 3)
* => yields 4, 5, 4, 3, 2, 1
*/

function *skipUntil(predicateFn) {
  let skipping = true
  for (const item of this) {
    skipping = skipping && !predicateFn(item)
    if (!skipping) yield item
  }
}
```
### Skip While
Skips items while predicateFn returns true, yielding each thereafter. Inverse of [take while](#take-while).

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[predicateFn](#predicate-function)** | function called with each item. |

```js
/**
*
* @type {GeneratorFunction}
* @param {predicateFn} predicateFn - function to apply each item to.
*
* Skip While an item is less than 3
* itrabble([1,2,3,4,5,4,3,2,1]).skipWhile(item => item < 3)
* => yields 4, 5, 4, 3, 2, 1
*/
function *skipWhile(predicateFn) {
  let skipping = true
  for (const item of this) {
    skipping = skipping && predicateFn(item)
    if (!skipping) yield item
  }
}

```
### Take
Yields given count of items from start, optionally offset by given index.

| Parameter | Description   | 
|-----------|---------------|
| _Number_ **count** | Number of items to take. |
| _Number_ **[offset=0]** | Optional offset index from which to start taking. Defaults to zero|

```js
/**
*
* @type {GeneratorFunction}
* @param {number} count - number of items to take.
* @param {number} [offset=0] - optional offset index from which to start taking.
*
* Take the first item
* itrabble([1,2,3,4,5]).take(1)
* => yield 1
*
* Take the second and third items
* itrabble([1,2,3,4,5]).take(2, 1)
* => yields 2, 3
*/
function *take(count, offset=0) {
  for (const item of this) {
    if (offset-- > 0) continue
    if (count-- === 0) break
    yield item
  }
}
```
### Take Until
Yields items until callback first returns true. Inverse of [skip until](#skip-until)

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[predicateFn](#predicate-function)** | function called with each item. |


```js
/**
*
* @type {GeneratorFunction}
* @param {predicateFn} predicateFn - function to apply each item to.
*
* Take Until an item is greater than 3
* itrabble([1,2,3,4,5]).takeUntil(item => item > 3)
* => yields 1, 2, 3
*/

function *takeUntil(predicateFn) {
  let taking = true
  for (const item of this) {
    taking = taking && !predicateFn(item)
    if (!taking) break
    yield item
  }
}

```
### Take While
Yields items until callback returns false. Inverse of [skip while](#skip-while).

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[predicateFn](#predicate-function)** | function called with each item. |

```js
/**
*
* @type {GeneratorFunction}
* @param {predicateFn} callback - function to apply each item to.
*
* Take While an item is less than 4
* itrabble([1,2,3,4,5,4,3,2,1]).takeWhile(item => item < 4)
* => yields 1, 2, 3
*/
function *takeWhile(predicateFn) {
  let taking = true
  for (const item of this) {
    taking = taking && predicateFn(item)
    if (!taking) break
    yield item
  }
}
```

### Zip
Zips iterated collection with any other given iterables.

| Parameter | Description   | 
|-----------|---------------|
| _...iterable_ **its** | variable number of iterables with which to zip. |

```js
/**
*
* @type {GeneratorFunction}
* @param {...iterable} its - variable number of iterables with which to zip.
* @yields {...*} values - the next value of each iterable being zipped.
*
* Zip itrabble over array with another array
* itrabble([1,2,3,4]).zip(['a','b','c','d'])
* => yields [1, 'a'], [2, 'b'], [3, 'c'], [4, 'd']
*
* Zip itrabble over array with a map
* itrabble([1,2,3,4]).zip(new Map([['a', 'A'], ['b','B'], ['c','C'], ['d','D']]))
* => yields [1, ['a', 'A']], [2, ['b','B']], [3, ['c','C']], [4, ['d','D']]
*/

function *zip(...its) {
  const iterators = [
    this[Symbol.iterator](),
    ...its.map(it => it[Symbol.iterator]())
  ]
  while (true) {
    const next = iterators.map(it => it.next())
    if (next.some(elm => elm.done)) break
    yield (next.map(elm => elm.value))
  }
}
```

### Zip All
Zips iterated collection with any given iterables, continuing until the largest iterable is complete, giving undefined values from any iterables that complete before then.
| Parameter | Description   | 
|-----------|---------------|
| _...iterable_ **its** | variable number of iterables with which to zip. |

```js
/**
*
* @type {GeneratorFunction}
* @param {...iterable} its - variable number of iterables with which to zip.
* @yields {...*} values - the next value of each iterable being zipped.
*
* zipAll itrabble over array with another array
* itrabble([1,2,3]).zipAll(['a','b','c','d'])
* => yields [1, 'a'], [2, 'b'], [3, 'c'], [undefined, 'd']
*
* zipAll itrabble over array with a map
* itrabble([1,2,3]).zipAll(new Map([['a', 'A'], ['b','B']]))
* => yields [1, ['a', 'A']], [2, ['b','B']], [3, undefined]]
*/

function *zipAll(...its) {
  const iterators = [
    this[Symbol.iterator](),
    ...its.map(it => it[Symbol.iterator]())
  ]
  while (true) {
    const next = iterators.map(it => it.next())
    if (next.every(elm => elm.done)) break
    yield (next.map(elm => elm.value))
  }
}
```
### Zip With
Zips iterated collection with any other given iterables, applying values from each step through given callback function. Effectively a zip and a map in one. Aka Zap!

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[variadicCallback](#variadic-callback)** | function called with one item from each iterable. |
| _...iterable_ **its** | variable number of iterables with which to zip. |

```js
/**
*
* @type {GeneratorFunction}
* @param {variadicCallback} callback - function that gets passed one of each
* iterable per iterating step.
* @param {...*} its - variable number of iterables to zip.
* @yields {*} - result of input values applied to mapFn.
*
* zipWith itrabble over array with another array
* itrabble([1,2,3,4]).zipWith((num, letter) => `${num}${letter}`, ['a','b','c','d'])
* => yields '1a', '2b', '3c', '4d'
*/

function *zipWith(callback, ...its) {
  const iterators = [
    this[Symbol.iterator](),
    ...its.map(it => it[Symbol.iterator]())
  ]
  while (true) {
    const next = iterators.map(it => it.next())
    if (next.every(elm => elm.done)) break
    yield (callback(...next.map(elm => elm.value)))
  }
}
```
***

## To Array
Converts iterable sequence into an Array, invoking any prior transforms.
```js
/**
*
* @function toArray
* @returns {Array} - the iterated context as an array.
*
* An `itrabble` is an iterable over the given values
* itrabble([1,2,3,4,5])
* => returns an iterable sequence yielding: { 1, 2, 3, 4, 5 }
*
* toArray invokes itrabble sequence, converting result into an array
* itrabble([1,2,3,4,5]).map(x => x * x).take(4).toArray()
* => returns an array: [1, 4, 9, 16]
*/

function toArray(){
  return Array.from(this)
}
```
## To Map
Converts iterable sequence into a Map, invoking any prior transforms. Optional mapFormatFn can be given to return a specific format for the Map.

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **[[mapFormatFn](#map-format-function)]** | Optional function to format map called with itrabble instance. |

```js
/**
* @type {Function}
* @param {mapFormatFn} mapFormatFn - optional function to format shape of
* @returns {Map} - the iterated context invoked and formatted into a Map.
* @throws {TypeError} - if the format is not suitable for conversion into a Map.
*
* An `itrabble` is an iterable over the given values
* itrabble([[1,2],[3,4],5])
* => returns an iterable sequence yielding: { [1, 2], [3, 4], 5 }
*
* Calling toMap on a malformed map shape throws error
* itrabble([[1,2],[3,4],5]).toMap()
* => TypeError: Iterator value 5 is not an entry object
*
* toMap on valid shape when no mapFormatFn given
* itrabble([[1,2],[3,4],5]).take(2).toMap()
* => new Map { 1 => 2, 3 => 4 }
*
* toMap passes context into a provided formatFn
* itrabble([[1,2],[3,4],5]).toMap(itr => itr.take(2)).toMap()
* => new Map { 1 => 2, 3 => 4 }
*/
function toMap(mapFormatFn) {
  if (formatFn != null) {
    return new Map(mapFormatFn(this))
  }
  return new Map(this)
}
```
### To Set
Converts iterable sequence into a Set, invoking any prior transforms.
```js
/**
*
* @type {Function}
* @returns {Set} - iterated context invoked and formatted into a Set.
*
* An `itrabble` is an iterable over the given values
* itrabble([1,2,3,4,5,4,3,2,1])
* => an iterable sequence yielding: { 1, 2, 3, 4, 5, 4, 3, 2, 1 }
*
* toSet converts straight into a Set
* itrabble([1,2,3,4,5,4,3,2,1]).toSet()
* => Set { 1, 2, 3, 4, 5}
*
* toSet invokes transforms before converting into Set
* itrabble([[1,2],[3,4],[5,4],[3,2],1]).take(2).toSet()
* => Set { [ 1, 2 ], [ 3, 4 ] }
*/
function toSet(){
  return new Set(this)
}
```

***

### Binary Callback
Function that takes two parameters

| Parameter | Description   | 
|-----------|---------------|
| _*_ **firstArg** | First argument. |
| _*_ **secondArg** | second argument. |

```js
/**
 * @function binaryCallback
 * @param {*} firstArg
 * @param {*} secondArg
 * @returns {*} result
 */
```
### Map Format Function
Function to format given context into a Map-friendly shape.

| Parameter | Description   | 
|-----------|---------------|
| _Itrabble_ **context** | Itrabble context applied to function. |

```js
/**
* @type {Function}
* @param {itrabble} context - itrabble context is applied to the format function.
* @returns {iterable} result - an iterable that can be used to instantiate
* a new Map.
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

### Variadic Callback
Callback function that accepts multiple parameters
```js
/**
* @function variadicCallback
* @param {...*} args
* @returns {*} result - result of applying args to callback.
*/
```
