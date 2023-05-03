Reduce values of array to a single value.

> Alternatives: [reduce], [reduceRight].<br>
> Similar: [map], [filter], [reject], [reduce].

<br>

```javascript
function reduce(x, fr, acc?)
// x:   an array
// fr:  reduce function (acc, v, i, x)
// acc: initial value
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.reduce(x, (acc, v) => acc+v);
// → 10

xarray.reduce(x, (acc, v) => acc+v, 100);
// → 110
```

<br>
<br>


## References

- [Data.List.reduce() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.reduce() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [iterable_reduce() : PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [std::reduce() : cppreference.com](https://en.cppreference.com/w/cpp/algorithm/reduce)
- [Array.reduce() : Sugar.js](https://sugarjs.com/docs/#/ES5/Array/reduce)


[reduce]: https://github.com/nodef/extra-array/wiki/reduce
[reduceRight]: https://github.com/nodef/extra-array/wiki/reduceRight
[map]: https://github.com/nodef/extra-array/wiki/map
[filter]: https://github.com/nodef/extra-array/wiki/filter
[reject]: https://github.com/nodef/extra-array/wiki/reject
