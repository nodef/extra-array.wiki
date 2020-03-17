Flattens nested array to given depth.

```javascript
array.flatten(x, [dep]);
// x:   a nested array
// dep: maximum depth (-1)
// --> flattened
```

```javascript
const array = require('extra-array');

var x = [[1, 2], [3, [4, [5]]]];
array.flatten(x);
// [1, 2, 3, 4, 5]

array.flatten(x, 1);
// [1, 2, 3, [4, [5]]]

array.flatten(x, 2);
// [1, 2, 3, 4, [5]]
```

### references

- [Array.prototype.flat(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten(): lodash](https://lodash.com/docs/#flatten)
