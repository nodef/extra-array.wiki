Count occurrences of values.

> Alternatives: [count], [countAs].<br>
> Similar: [count], [partition].

<br>

```javascript
function countAs(x, fm)
// x:  an array
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 1, 2, 2, 4];
xarray.countAs(x);
// → Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = [1, 2, 3, 4];
xarray.countAs(x, v => v % 2);
// → Map(2) { 1 => 2, 0 => 2 }
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)


[count]: https://github.com/nodef/extra-array/wiki/count
[countAs]: https://github.com/nodef/extra-array/wiki/countAs
[partition]: https://github.com/nodef/extra-array/wiki/partition
