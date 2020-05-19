Removes last value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [default], [update].<br>
> Similar: [push], [pop], [shift], [unshift].

```javascript
array.pop$(x);
// x: an array (updated)
// --> value
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.pop(x);
// [ 1, 2 ]

x;
// [ 1, 2 ]

var x = [1, 2, 3, 4];
array.pop(x);
// [ 1, 2, 3 ]
```

### references

- [Array.prototype.pop: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop)

[default]: https://github.com/nodef/extra-array/wiki/pop
[update]: https://github.com/nodef/extra-array/wiki/pop$
[push]: https://github.com/nodef/extra-array/wiki/push
[pop]: https://github.com/nodef/extra-array/wiki/pop
[shift]: https://github.com/nodef/extra-array/wiki/shift
[unshift]: https://github.com/nodef/extra-array/wiki/unshift
[:running:]: https://npm.runkit.com/@extra-array/pop-update
[:package:]: https://www.npmjs.com/package/@extra-array/pop-update
[:moon:]: https://www.npmjs.com/package/@extra-array/pop-update.min
[:vhs:]: https://asciinema.org/a/319404
[:ledger:]: https://unpkg.com/@extra-array/pop-update/
