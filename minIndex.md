Finds index of smallest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [max], [maxIndex].<br>
> Similar: [min], [max], [range].

```javascript
iterable.minIndex(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.minIndex(x);
// 3                ^

array.minIndex(x, (a, b) => Math.abs(a) - Math.abs(b));
// 0     ^

array.minIndex(x, null, v => Math.abs(v));
// 0     ^
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
