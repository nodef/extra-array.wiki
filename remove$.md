Removes value at index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [get], [set], [remove].

```javascript
array.remove$(x, i);
// x: an array (updated)
// i: index
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.remove$(x, 2);
// [ 1, 2, 4, 5 ]

x;
// [ 1, 2, 4, 5 ]
```

### references

- [Array.prototype.splice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:running:]: https://npm.runkit.com/@extra-iterable/remove
[:package:]: https://www.npmjs.com/package/@extra-iterable/remove
[:moon:]: https://www.npmjs.com/package/@extra-iterable/remove.min
[:ledger:]: https://unpkg.com/@extra-iterable/remove/
[get]: https://github.com/nodef/extra-iterable/wiki/get
[set]: https://github.com/nodef/extra-iterable/wiki/set
[remove]: https://github.com/nodef/extra-iterable/wiki/remove
[:vhs:]: https://asciinema.org/a/339804
[:running:]: https://npm.runkit.com/@extra-array/remove-update
[:package:]: https://www.npmjs.com/package/@extra-array/remove-update
[:moon:]: https://www.npmjs.com/package/@extra-array/remove-update.min
[:ledger:]: https://unpkg.com/@extra-array/remove-update/
