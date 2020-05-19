Binary searches closest value in [sorted] array. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [left], [right], [any], [closest].

```javascript
array.bsearchClosest(x, v, [fc], [fm]);
// x:  an array (sorted)
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> index of closest value
```

```javascript
const array = require('extra-array');

array.bsearchClosest([1, 3, 5, 7], 5);
// 2                        ^ found

array.bsearchClosest([1, 3, 5, 7], 4);
// 2                        ^ closest

array.bsearchClosest([4, 4, 4, 4], 4);
// 2                        ^ not left/right most

array.bsearchClosest(['b', 'GB', 'KB', 'MB'], 'kB', (a, b) => {
  return a.toLowerCase().localeCompare(b.toLowerCase());
});
// 2                              ^ case insensitive
```

### references

- [array-binsearch: @krisselden](https://www.npmjs.com/package/array-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)
- [binary-search: @darkskyapp](https://www.npmjs.com/package/binary-search)

[sorted]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort
[left]: https://github.com/nodef/extra-array/wiki/bsearch
[right]: https://github.com/nodef/extra-array/wiki/bsearchRight
[any]: https://github.com/nodef/extra-array/wiki/bsearchAny
[closest]: https://github.com/nodef/extra-array/wiki/bsearchClosest
[:running:]: https://npm.runkit.com/@extra-array/bsearch-closest
[:package:]: https://www.npmjs.com/package/@extra-array/bsearch-closest
[:moon:]: https://www.npmjs.com/package/@extra-array/bsearch-closest.min
[:vhs:]: https://asciinema.org/a/319331
[:ledger:]: https://unpkg.com/@extra-array/bsearch-closest/
