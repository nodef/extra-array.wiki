Converts iterator to iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [fromRange], [fromApply].
> Similar: [isIterator], [iterator], [from].

```javascript
iterable.from(x);
// x: an iterator
```

```javascript
const array = require('extra-array');

var x = [1, 2].values();
array.from(x);
// [ 1, 2 ]
```

### references

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)
