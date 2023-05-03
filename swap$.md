Exchange two values!

> Alternatives: [swap], [swap$].

<br>

```javascript
function swap$(x, i, j)
// x: an array (updated!)
// i: an index
// j: another index
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.swap$(x, 0, 1);
// → [ 2, 1, 3, 4 ]

x;
// → [ 2, 1, 3, 4 ]

var x = [1, 2, 3, 4];
xarray.swap$(x, 0, 3);
// → [ 4, 2, 3, 1 ]
```

<br>
<br>


## References

- [List-Extra.swapAt() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)
- [Collections.swap() : Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap : @alferov](https://www.npmjs.com/package/pure-swap)


[swap]: https://github.com/nodef/extra-array/wiki/swap
[swap$]: https://github.com/nodef/extra-array/wiki/swap$
