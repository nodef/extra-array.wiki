Checks if iterable has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [keys], [values], [entries].

```javascript
iterable.includes(x, v);
// x: an iterable
// v: search value
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3];
array.includes(x, 3);
// false

array.includes(x, -3);
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
