Arranges values in an order.
> Alternatives: [compare], [compare-update], [map], [map-update].

```javascript
array.sortOn$(x, [fn], [ths]);
// x:   an array (updated)
// fn:  map function (v, i, x)
// ths: this argument
// --> x
```

```javascript
const array = require('extra-array');

var x = [-3, -2, 1, 4];
array.sortOn$(x, v => Math.abs(v));
// [ 1, -2, -3, 4 ]

x;
// [ 1, -2, -3, 4 ]

var x = ['B', 'D', 'a', 'c'];
array.sortOn$(x, v => v.toLowerCase());
// [ 'a', 'B', 'c', 'D' ]
```

### references

- [Data.Sort.sortOn(): Haskell](https://hackage.haskell.org/package/sort-1.0.0.0/docs/Data-Sort.html#v:sortOn)
