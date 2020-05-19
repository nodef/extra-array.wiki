Adds values to the end. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [push], [push$].<br>
> Similar: [push], [pop], [shift], [unshift].

```javascript
array.push(x, ...vs);
// x:  an array
// vs: values to add
// --> array
```

```javascript
const array = require('extra-array');

var x = [1, 2];
array.push(x, 3);
// [ 1, 2, 3 ]

array.push(x, 3, 4);
// [ 1, 2, 3, 4 ]
```

### references

- [Array.prototype.push: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:running:]: https://npm.runkit.com/@extra-array/push
[:package:]: https://www.npmjs.com/package/@extra-array/push
[:moon:]: https://www.npmjs.com/package/@extra-array/push.min
[:vhs:]: https://asciinema.org/a/319409
[:ledger:]: https://unpkg.com/@extra-array/push/
