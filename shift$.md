Removes first value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [default], [update].<br>
> Similar: [push], [pop], [shift], [unshift].

```javascript
array.shift$(x);
// x: an array (updated)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.shift$(x);
// [2, 3]

x;
// [2, 3]

var x = [1, 2, 3, 4];
array.shift$(x);
// [2, 3, 4]
```

### references

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)

[default]: https://github.com/nodef/extra-array/wiki/shift
[update]: https://github.com/nodef/extra-array/wiki/shift$
[push]: https://github.com/nodef/extra-array/wiki/push
[pop]: https://github.com/nodef/extra-array/wiki/pop
[shift]: https://github.com/nodef/extra-array/wiki/shift
[unshift]: https://github.com/nodef/extra-array/wiki/unshift
[:running:]: https://npm.runkit.com/@extra-array/shift-update
[:package:]: https://www.npmjs.com/package/@extra-array/shift-update
[:moon:]: https://www.npmjs.com/package/@extra-array/shift-update.min
[:vhs:]: https://asciinema.org/a/319423
[:ledger:]: https://unpkg.com/@extra-array/shift-update/
