Binary searches value in [sorted] array.
> Alternatives: [closest], [left], [right].

```javascript
array.bsearch(x, v, fn);
// x:  an array (sorted)
// v:  value to find
// fn: compare function (a, b)
// --> index of value | ~(index of closest value)
```

```javascript
const array = require('extra-array');

array.bsearch([21, 42, 91, 91], 42);
// 1

array.bsearch([21, 42, 91, 91], 42, (a, b) => a===b? 0 : (a<b? -1:1));
// 1

array.bsearch(['G', 'KG', 'KG', 'MG'], 'g', (a, b, i) => a.toLowerCase().localeCompare(b.toLowerCase()));
// -2 (-ve => not found, closest: ~(-2) = 1)
```

### references

- [array-binsearch: @krisselden](https://www.npmjs.com/package/array-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[sorted]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort
[closest]: https://github.com/nodef/extra-array/wiki/bsearchc
[left]: https://github.com/nodef/extra-array/wiki/bsearchl
[right]: https://github.com/nodef/extra-array/wiki/bsearchr
