Picks an arbitrary value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [value], [values], [hasValue], [searchValue].

<br>

```javascript
array.value(x, [r]);
// x: an array
// r: random seed 0->1
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.value(x);
// 3

array.value(x, 0.5);
// 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)

[:running:]: https://npm.runkit.com/@extra-array/value
[:package:]: https://www.npmjs.com/package/@extra-array/value
[:moon:]: https://www.npmjs.com/package/@extra-array/value.min
[:ledger:]: https://unpkg.com/@extra-array/value/
[value]: https://github.com/nodef/extra-array/wiki/value
[values]: https://github.com/nodef/extra-array/wiki/values
[hasValue]: https://github.com/nodef/extra-array/wiki/hasValue
[:vhs:]: https://asciinema.org/a/332152
[searchValue]: https://github.com/nodef/extra-array/wiki/searchValue
