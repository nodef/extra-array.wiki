Finds first index of a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [indexOf], [lastIndexOf].

```javascript
array.indexOf(x, v, [i]);
// x: an array
// v: search value
// i: start index
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 2, 5];
array.indexOf(x, 2);
// 1        ^

var x = [1, 2, 3, 2, 5];
array.indexOf(x, 2, 2);
// 3              ^
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [Array.prototype.indexOf: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)

[indexOf]: https://github.com/nodef/extra-array/wiki/indexOf
[lastIndexOf]: https://github.com/nodef/extra-array/wiki/lastIndexOf
[:running:]: https://npm.runkit.com/@extra-array/index-of
[:vhs:]: https://asciinema.org/a/331740
[:package:]: https://www.npmjs.com/package/@extra-array/index-of
[:moon:]: https://www.npmjs.com/package/@extra-array/index-of.min
[:ledger:]: https://unpkg.com/@extra-array/index-of/
