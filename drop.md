Drops given number of values from iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [take], [takeWhile].<br>
> Similar: [take], [drop].

```javascript
iterable.drop(x, [n]);
// x: an iterable
// n: number of values
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.drop(x, 2);
// [ 3, 4, 5 ]

array.drop(x, 3);
// [ 4, 5 ]
```

### references

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
