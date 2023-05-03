Keep values which pass a test!

> Alternatives: [filter], [filter$], [filterAt].<br>
> Similar: [map], [filter], [reject], [reduce].

<br>

```javascript
function filter$(x, ft)
// x:  an array (updated!)
// ft: test function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.filter$(x, v => v % 2 === 1);
// → [ 1, 3, 5 ]

x;
// → [ 1, 3, 5 ]

var x = [1, 2, 3, 4, 5];
xarray.filter$(x, v => v % 2 === 0);
// → [ 2, 4 ]
```

<br>
<br>


## References

- [Data.List.filter() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
- [Array.filter() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [array_filter() : PHP](https://www.php.net/manual/en/function.array-filter.php)
- [_.remove() : Lodash](https://lodash.com/docs/4.17.15#remove)
- [_.without() : Lodash](https://lodash.com/docs/4.17.15#without)
- [_.compact() : Lodash](https://lodash.com/docs/4.17.15#compact)
- [_.pull() : Lodash](https://lodash.com/docs/4.17.15#pull)
- [_.pullAll() : Lodash](https://lodash.com/docs/4.17.15#pullAll)
- [_.pullAllBy() : Lodash](https://lodash.com/docs/4.17.15#pullAllBy)
- [_.pullAllWith() : Lodash](https://lodash.com/docs/4.17.15#pullAllWith)
- [Array.filter() : Sugar.js](https://sugarjs.com/docs/#/Array/filter)
- [Array.exclude() : Sugar.js](https://sugarjs.com/docs/#/Array/exclude)
- [Array.compact() : Sugar.js](https://sugarjs.com/docs/#/Array/compact)
- [array-tools.where : @75lb](https://www.npmjs.com/package/array-tools)


[filter]: https://github.com/nodef/extra-array/wiki/filter
[filter$]: https://github.com/nodef/extra-array/wiki/filter$
[map]: https://github.com/nodef/extra-array/wiki/map
[reduce]: https://github.com/nodef/extra-array/wiki/reduce
[filterAt]: https://github.com/nodef/extra-array/wiki/filterAt
[reject]: https://github.com/nodef/extra-array/wiki/reject
