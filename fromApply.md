Generates iterable from function application. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [fromRange], [fromApply].

```javascript
iterable.fromApply(v, [fn], [n]);
// v:  start value
// fn: map function (v, i, x)
// n:  number of values (-1 => Inf)
```

```javascript
const array = require('extra-array');

array.fromApply(2, v => v+2, 4);
// [ 2, 4, 6, 8 ]

array.fromApply(2, v => v*2, 4);
// [ 2, 4, 8, 16 ]
```
