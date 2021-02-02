Lists all possible subsequences.
[:package:](https://www.npmjs.com/package/@extra-array/subsequences)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-array)
[:running:](https://npm.runkit.com/@extra-array/subsequences)
[:vhs:](https://asciinema.org/a/332139)
[:moon:](https://www.npmjs.com/package/@extra-array/subsequences.min)
[:scroll:](https://unpkg.com/@extra-array/subsequences/)
[:newspaper:](https://nodef.github.io/extra-array/)
[:blue_book:](https://github.com/nodef/extra-array/wiki/)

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

[subsequence]: https://github.com/nodef/extra-array/wiki/subsequence
[subsequences]: https://github.com/nodef/extra-array/wiki/subsequences
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[searchSubsequence]: https://github.com/nodef/extra-array/wiki/searchSubsequence
