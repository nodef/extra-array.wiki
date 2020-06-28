Gets value at index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [hasValue], [hasPrefix], [hasSuffix], [hasInfix], [hasSubsequence], [hasPermutation], [hasPath].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].

```javascript
array.get(x, i);
// x: an array
// i: index (-ve: from right)
```

```javascript
const array = require('extra-array');

var x = [[2, 4], 6, 8];
array.hasPath(x, [1]);
// true

array.hasPath(x, [0, 1]);
// true

array.hasPath(x, [0, 1, 2]);
// false
```

### references

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

