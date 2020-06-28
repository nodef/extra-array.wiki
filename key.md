Picks an arbitrary value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [key], [keys], [hasKey].

```javascript
array.value(x, [r]);
// x: an array
// r: random seed 0->1
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.key(x);
// 2

array.key(x, 0.5);
// 1
```

### references

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

