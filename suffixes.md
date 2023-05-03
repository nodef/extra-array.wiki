Obtain all possible suffixes.

> Alternatives: [isuffixes], [suffixes].<br>
> Similar: [randomSuffix], [suffixes], [hasSuffix].

<br>

```javascript
function suffixes(x, n)
// x: an array
// n: number of values [-1 ⇒ any]
```

```javascript
const xarray = require('extra-array');

xarray.suffixes([1, 2]);
// → [ [ 1, 2 ], [ 2 ], [] ]

xarray.suffixes([1, 2, 3]);
// → [ [ 1, 2, 3 ], [ 2, 3 ], [ 3 ], [] ]
```

<br>
<br>


## References

- [Data.List.tails() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tails)


[randomSuffix]: https://github.com/nodef/extra-array/wiki/randomSuffix
[suffixes]: https://github.com/nodef/extra-array/wiki/suffixes
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
[isuffixes]: https://github.com/nodef/extra-array/wiki/isuffixes
