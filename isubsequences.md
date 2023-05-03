List all possible subsequences.

> Alternatives: [isubsequences], [subsequences].<br>
> Similar: [randomSubsequence], [subsequences], [hasSubsequence], [searchSubsequence].

<br>

```javascript
function isubsequences(x, n)
// x: an array
// n: number of values [-1 ⇒ any]
```

```javascript
const xarray = require('extra-array');

[...xarray.isubsequences([1, 2])];
// → [ [], [ 1 ], [ 2 ], [ 1, 2 ] ]

[...xarray.isubsequences([1, 2, 3])];
// → [
//   [],       [ 1 ],
//   [ 2 ],    [ 1, 2 ],
//   [ 3 ],    [ 1, 3 ],
//   [ 2, 3 ], [ 1, 2, 3 ]
// ]
```

<br>
<br>


## References

- [Data.List.subsequences() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)


[randomSubsequence]: https://github.com/nodef/extra-array/wiki/randomSubsequence
[subsequences]: https://github.com/nodef/extra-array/wiki/subsequences
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[searchSubsequence]: https://github.com/nodef/extra-array/wiki/searchSubsequence
[isubsequences]: https://github.com/nodef/extra-array/wiki/isubsequences
