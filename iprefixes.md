List all possible prefixes.

> Alternatives: [iprefixes], [prefixes].<br>
> Similar: [randomPrefix], [prefixes], [hasPrefix].

<br>

```javascript
function iprefixes(x, n)
// x: an array
// n: number of values [-1 ⇒ any]
```

```javascript
const xarray = require('extra-array');

[...xarray.iprefixes([1, 2])];
// → [ [], [ 1 ], [ 1, 2 ] ]

[...xarray.iprefixes([1, 2, 3])];
// → [ [], [ 1 ], [ 1, 2 ], [ 1, 2, 3 ] ]
```

<br>
<br>


## References

- [Data.List.inits() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:inits)


[randomPrefix]: https://github.com/nodef/extra-array/wiki/randomPrefix
[prefixes]: https://github.com/nodef/extra-array/wiki/prefixes
[hasPrefix]: https://github.com/nodef/extra-array/wiki/hasPrefix
[iprefixes]: https://github.com/nodef/extra-array/wiki/iprefixes
