Checks if all values satisfy a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [some], [every].

```javascript
array.every(x, fn, [ths]);
// x:   an array
// fn:  test function (v, i ,x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.every(x, v => v > 0);
// false

array.every(x, v => v > -10);
// true
```

### references

- [Array.prototype.every: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
- [all: Python](https://docs.python.org/3/library/functions.html#all)
- [Array.every: sugarjs](https://sugarjs.com/docs/#/Array/every)
- [Array.none: sugarjs](https://sugarjs.com/docs/#/Array/none)

[:running:]: https://npm.runkit.com/@extra-array/every
[:package:]: https://www.npmjs.com/package/@extra-array/every
[:moon:]: https://www.npmjs.com/package/@extra-array/every.min
[:ledger:]: https://unpkg.com/@extra-array/every/
[some]: https://github.com/nodef/extra-array/wiki/some
[every]: https://github.com/nodef/extra-array/wiki/every
[:vhs:]: https://asciinema.org/a/332042
