List all possible infixes.

> Alternatives: [iinfixes], [infixes].<br>
> Similar: [randomInfix], [infixes], [hasInfix], [searchInfix].

<br>

```javascript
function iinfixes(x, n)
// x: an array
// n: number of values [-1 ⇒ any]
```

```javascript
const xarray = require('extra-array');

[...xarray.iinfixes([1, 2])];
// → [ [], [ 1 ], [ 1, 2 ], [ 2 ] ]

[...xarray.iinfixes([1, 2, 3])];
// → [ [], [ 1 ], [ 1, 2 ], [ 1, 2, 3 ], [ 2 ], [ 2, 3 ], [ 3 ] ]
```

<br>
<br>


## References

- [Data.List.infixes() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:infixes)


[randomInfix]: https://github.com/nodef/extra-array/wiki/randomInfix
[infixes]: https://github.com/nodef/extra-array/wiki/infixes
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[searchInfix]: https://github.com/nodef/extra-array/wiki/searchInfix
[iinfixes]: https://github.com/nodef/extra-array/wiki/iinfixes
