Converts iterable to array. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [from], [from$], [fromRange], [fromApply].

<br>

```javascript
array.from$(x);
// x: an iterable (updatable if array)
```

```javascript
const array = require('extra-array');

var x = [1, 2].values();
array.from$(x);
// [ 1, 2 ]
```

<br>
<br>


## References

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)
- [Array.from: sugarjs](https://sugarjs.com/docs/#/ES6/Array/from)

[from]: https://github.com/nodef/extra-array/wiki/from
[fromRange]: https://github.com/nodef/extra-array/wiki/fromRange
[fromApply]: https://github.com/nodef/extra-array/wiki/fromApply
[isIterator]: https://github.com/nodef/extra-array/wiki/isIterator
[iterator]: https://github.com/nodef/extra-array/wiki/iterator
[:vhs:]: https://asciinema.org/a/332054
[:running:]: https://npm.runkit.com/@extra-array/from-update
[:package:]: https://www.npmjs.com/package/@extra-array/from-update
[:moon:]: https://www.npmjs.com/package/@extra-array/from-update.min
[:ledger:]: https://unpkg.com/@extra-array/from-update/
[from$]: https://github.com/nodef/extra-array/wiki/from$
