Checks if array has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [keys], [values], [entries].

```javascript
array.includes(x, v);
// x: an array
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

[keys]: https://github.com/nodef/extra-array/wiki/keys
[values]: https://github.com/nodef/extra-array/wiki/values
[entries]: https://github.com/nodef/extra-array/wiki/entries
[:running:]: https://npm.runkit.com/@extra-array/includes
[:vhs:]: https://asciinema.org/a/331739
[:package:]: https://www.npmjs.com/package/@extra-array/includes
[:moon:]: https://www.npmjs.com/package/@extra-array/includes.min
[:ledger:]: https://unpkg.com/@extra-array/includes/
