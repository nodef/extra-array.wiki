Adds values to the end. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [push], [push$].<br>
> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
array.push$(x, ...vs);
// x:  an array (updated)
// vs: values to add
// --> x
```

```javascript
const array = require("extra-array");

var x = [1, 2];
array.push$(x, 3);
// [ 1, 2, 3 ]

x;
// [ 1, 2, 3 ]

var x = [1, 2];
array.push$(x, 3, 4);
// [ 1, 2, 3, 4 ]
```

<br>
<br>


## References

- [Array.prototype.push: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)

[:running:]: https://npm.runkit.com/@extra-array/push-update
[:package:]: https://www.npmjs.com/package/@extra-array/push-update
[:moon:]: https://www.npmjs.com/package/@extra-array/push-update.min
[:ledger:]: https://unpkg.com/@extra-array/push-update/
[push]: https://github.com/nodef/extra-array/wiki/push
[push$]: https://github.com/nodef/extra-array/wiki/push$
[pop]: https://github.com/nodef/extra-array/wiki/pop
[shift]: https://github.com/nodef/extra-array/wiki/shift
[unshift]: https://github.com/nodef/extra-array/wiki/unshift
[:vhs:]: https://asciinema.org/a/332111
