Extracts given number of values from iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [take], [takeWhile].<br>
> Similar: [take], [drop].

```javascript
iterable.take(x, [n]);
// x: an iterable
// n: number of values
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.take(x, 2);
// [ 1, 2 ]

array.take(x, 3);
// [ 1, 2, 3 ]
```

### references

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
