Splits array into values, which do/dont satisfy the test.

```javascript
array.partition(x, fn, [ths]);
// x:   an array
// fn:  test function (v, i, x)
// ths: this argument
// --> [[...satisfies], [...doesnt]]
```

```javascript
const array = require('extra-array');

array.partition([1, 2, 3, 4], v => v % 2 == 0);
// [ [ 2, 4 ], [ 1, 3 ] ]

array.partition([1, 2, 3, 4, 5], v => v % 2 == 1);
// [ [ 1, 3, 5 ], [ 2, 4 ] ]
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)
