List all possible permutations.

> Alternatives: [ipermutations], [permutations].<br>
> Similar: [randomPermutation], [permutations], [hasPermutation].

<br>

```javascript
function ipermutations(x, n)
// x: an array
// n: number of values [-1 ⇒ any]
```

```javascript
const xarray = require('extra-array');

[...xarray.ipermutations([1, 2])];
// → [ [], [ 1 ], [ 2 ], [ 1, 2 ], [ 2, 1 ] ]

[...xarray.ipermutations([1, 2, 3])];
// → [
//   [],          [ 1 ],
//   [ 2 ],       [ 3 ],
//   [ 1, 2 ],    [ 1, 3 ],
//   [ 2, 1 ],    [ 2, 3 ],
//   [ 3, 1 ],    [ 3, 2 ],
//   [ 1, 2, 3 ], [ 1, 3, 2 ],
//   [ 2, 1, 3 ], [ 2, 3, 1 ],
//   [ 3, 1, 2 ], [ 3, 2, 1 ]
// ]

[...xarray.ipermutations([1, 2, 3], 2)];
// → [ [ 1, 2 ], [ 1, 3 ], [ 2, 1 ], [ 2, 3 ], [ 3, 1 ], [ 3, 2 ] ]
```

<br>
<br>


## References

- [Data.List.permutations() : Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:permutations)


[randomPermutation]: https://github.com/nodef/extra-array/wiki/randomPermutation
[permutations]: https://github.com/nodef/extra-array/wiki/permutations
[hasPermutation]: https://github.com/nodef/extra-array/wiki/hasPermutation
[ipermutations]: https://github.com/nodef/extra-array/wiki/ipermutations
