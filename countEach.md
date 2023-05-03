Count occurrences of each distinct value.

> Alternatives: [count], [countEach].<br>
> Similar: [count], [segregate].

<br>

```javascript
function countEach(x, fm)
// x:  an array
// fm: map function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 1, 2, 2, 4];
xarray.countEach(x);
// → Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = [1, 2, 3, 4];
xarray.countEach(x, v => v % 2);
// → Map(2) { 1 => 2, 0 => 2 }
```

<br>
<br>


## References

- [List-Extra.count() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy() : Lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)


[count]: https://github.com/nodef/extra-array/wiki/count
[countEach]: https://github.com/nodef/extra-array/wiki/countEach
[segregate]: https://github.com/nodef/extra-array/wiki/partition
