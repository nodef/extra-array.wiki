Sorts based on map function (once per value).

```javascript
array.sortOn$(x, [fn], [ths]);
// x:   an array (updated)
// fn:  map function (v, i, x)
// ths: this argument
// --> x
```

```javascript
const array = require('extra-array');

var a = [-3, -2, 1, 4];
array.sortOn$(a, v => Math.abs(v));
// [ 1, -2, -3, 4 ]

a;
// [ 1, -2, -3, 4 ]

var b = ['B', 'D', 'a', 'c'];
array.sortOn$(b, v => v.toLowerCase());
// [ 'a', 'B', 'c', 'D' ]

b;
// [ 'a', 'B', 'c', 'D' ]
```

### references

- [Data.Sort.sortOn: Haskell](https://hackage.haskell.org/package/sort-1.0.0.0/docs/Data-Sort.html#v:sortOn)
