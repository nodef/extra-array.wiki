Count values which satisfy a test.

> Alternatives: [count], [countEach].<br>
> Similar: [count], [segregate].

<br>

```javascript
function count(x, ft)
// x:  an array
// ft: test function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 1, 2, 2, 4];
xarray.count(x, v => v % 2 === 1);
// → 2

xarray.count(x, v => v % 2 === 0);
// → 3
```

<br>
<br>


## References

- [List-Extra.count() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy() : Lodash](https://lodash.com/docs/4.17.15#countBy)
- [Array.count() : Sugar.js](https://sugarjs.com/docs/#/Array/count)
- [count-iterable-values : @zeke](https://www.npmjs.com/package/count-iterable-values)


[count]: https://github.com/nodef/extra-array/wiki/count
[countEach]: https://github.com/nodef/extra-array/wiki/countEach
[segregate]: https://github.com/nodef/extra-array/wiki/partition
