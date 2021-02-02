Joins values together. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [concat], [join].

<br>

```javascript
array.join(x, [sep]);
// x:   an array
// sep: separator (,)
```

```javascript
const array = require('extra-array');

var x = [1, 2];
array.join(x);
// '1,2'

array.join(x, ' : ');
// '1 : 2'
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
- [_.join: lodash](https://lodash.com/docs/4.17.15#join)

[:running:]: https://npm.runkit.com/@extra-array/join
[:package:]: https://www.npmjs.com/package/@extra-array/join
[:moon:]: https://www.npmjs.com/package/@extra-array/join.min
[:ledger:]: https://unpkg.com/@extra-array/join/
[:vhs:]: https://asciinema.org/a/332086
[concat]: https://github.com/nodef/extra-array/wiki/concat
[join]: https://github.com/nodef/extra-array/wiki/join
