Sorts based on compare function (optional).

```javascript
array.sort(x, [fn]);
// x:  an array
// fn: compare function (a, b)
// --> sorted array
```

```javascript
const array = require('extra-array');

var a = [-2, -3, 1, 4];
array.sort(a);
// [ -3, -2, 1, 4 ]

array.sort(a, (a, b) => Math.abs(a) - Math.abs(b));
// [ 1, -2, -3, 4 ]

var b = ['D', 'B', 'a', 'c'];
array.sort(b);
// [ 'B', 'D', 'a', 'c' ]

array.sort(b, (a, b) => a.toLowerCase().localeCompare(b.toLowerCase()));
// [ 'a', 'B', 'c', 'D' ]
```

### references

- [Array.prototype.sort(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [Data.Sort.sortBy: Haskell](https://hackage.haskell.org/package/sort-1.0.0.0/docs/Data-Sort.html#v:sortBy)
- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)
