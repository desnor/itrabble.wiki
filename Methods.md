# Itrabble Methods

## (**Work In Progress**)

* [First](#first)
* [Filter](#filter)
* [ForEach](#foreach)

### First
Get the first item from the provided iterable source
```js
// itrabble([1,2,3]).first() => yields 1

function *first() {
  for (const elm of this) {
    yield elm
    break
  }
}

```

### Filter
Filters items that return true from the given predicate function.

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **predicateFn** | function called for each item & (optional) index. |

```js
/*
Filter numbers greater than 1
itrabble([1,2,3]).filter(x => x > 1) yields => 2, 3

Filter numbers greater than 1 and index of less than two
itrabble([1,2,3]).filter((x, index) => x > 1 && index < 2) yields => 2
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

### ForEach
Pass each item through callback function. Doesn't use return value of callback.

| Parameter | Description   | 
|-----------|---------------|
| _Function_ **callback** | The callback for each item and (optional) index. |

```js
/*
Log each item with its index:
itrabble([1,2,3]).forEach((x, index) => console.log(`${index}: ${x}`))
logs:
=> 0: 1
=> 1: 2
=> 2: 3
and yields 1, 2, 3
*/
function *forEach(callback) {
  let index = 0
  for (const item of this) {
    callback(item, index++)
    yield item
  }
}
```