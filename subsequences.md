Lists all possible subsequences. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [subsequence], [subsequences], [hasSubsequence], [searchSubsequence].

<br>

```javascript
array.subsequences(x, [n]);
// x: an array
// n: number of values (-1 => any)
```

```javascript
const array = require("extra-array");

[...array.subsequences([1, 2])];
// [ [], [ 1 ], [ 2 ], [ 1, 2 ] ]

[...array.subsequences([1, 2, 3])];
// [
//   [],       [ 1 ],
//   [ 2 ],    [ 1, 2 ],
//   [ 3 ],    [ 1, 3 ],
//   [ 2, 3 ], [ 1, 2, 3 ]
// ]
```

<br>
<br>


## References

- [Data.List.subsequences: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:subsequences)

[:running:]: https://npm.runkit.com/@extra-array/subsequences
[:package:]: https://www.npmjs.com/package/@extra-array/subsequences
[:moon:]: https://www.npmjs.com/package/@extra-array/subsequences.min
[subsequence]: https://github.com/nodef/extra-array/wiki/subsequence
[subsequences]: https://github.com/nodef/extra-array/wiki/subsequences
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[:ledger:]: https://unpkg.com/@extra-array/subsequences/
[:vhs:]: https://asciinema.org/a/332139
[searchSubsequence]: https://github.com/nodef/extra-array/wiki/searchSubsequence
