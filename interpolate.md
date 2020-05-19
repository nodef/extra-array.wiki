Estimates new values between existing ones. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [interleave], [intermix], [intersperse], [interpolate].

```javascript
iterable.interpolate(x, fn);
// x:  an iterable
// fn: combine function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.interpolate(x, (a, b) => (a + b)/2);
// [ 1, 1.5, 2, 2.5, 3 ]
```
