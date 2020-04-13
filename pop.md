Removes last value. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [default], [update].<br>
> Similar: [push], [pop], [shift], [unshift].

```javascript
array.pop(x);
// x: an array
// --> [value, array]
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.pop(x);
// [3, [1, 2]]

var x = [1, 2, 3, 4];
array.pop(x);
// [4, [1, 2, 3]]
```

### references

- [Array.prototype.pop(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop)
- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)

[default]: https://github.com/nodef/extra-array/wiki/pop
[update]: https://github.com/nodef/extra-array/wiki/pop$
[push]: https://github.com/nodef/extra-array/wiki/push
[pop]: https://github.com/nodef/extra-array/wiki/pop
[shift]: https://github.com/nodef/extra-array/wiki/shift
[unshift]: https://github.com/nodef/extra-array/wiki/unshift
[:running:]: https://npm.runkit.com/@extra-array/pop
[:package:]: https://www.npmjs.com/package/@extra-array/pop
[:moon:]: https://www.npmjs.com/package/@extra-array/pop.min
[:vhs:]: https://asciinema.org/a/319405
