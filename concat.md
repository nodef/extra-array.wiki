Appends arrays together. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [default], [update].

```javascript
array.concat(...xs);
// xs: arrays
```

```javascript
const array = require('extra-array');

var x = [1, 2];
var y = [3, 4];
array.concat(x, y);
// [ 1, 2, 3, 4 ]

array.concat(x, y, y);
// [ 1, 2, 3, 4, 3, 4 ]
```

### references

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)

[default]: https://github.com/nodef/extra-array/wiki/concat
[update]: https://github.com/nodef/extra-array/wiki/concat$
[:running:]: https://npm.runkit.com/@extra-array/concat
[:package:]: https://www.npmjs.com/package/@extra-array/concat
[:moon:]: https://www.npmjs.com/package/@extra-array/concat.min
[:vhs:]: https://asciinema.org/a/319336
[:ledger:]: https://unpkg.com/@extra-array/concat/
