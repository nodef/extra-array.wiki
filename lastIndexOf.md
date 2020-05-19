Finds last index of a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [indexOf], [lastIndexOf].

```javascript
iterable.lastIndexOf(x, v, [i]);
// x: an iterable
// v: search value
// i: start index
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 2, 5];
array.lastIndexOf(x, 2);
// 3              ^

var x = [1, 2, 3, 2, 5];
array.lastIndexOf(x, 2, 2);
// 1        ^
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [Array.prototype.indexOf: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)
