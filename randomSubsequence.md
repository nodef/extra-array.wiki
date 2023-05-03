Pick an arbitrary subsequence.

> Similar: [randomSubsequence], [subsequences], [hasSubsequence], [searchSubsequence].

<br>

```javascript
function randomSubsequence(x, n, fr)
// x:  an array
// n:  number of values [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.randomSubsequence(x);
// → [ 1, 2 ]

xarray.randomSubsequence(x, 3);
// → [ 1, 3, 5 ]

xarray.randomSubsequence(x, 2);
// → [ 3, 5 ]
```

<br>
<br>


## References

- [shuffle() : PHP](https://www.php.net/manual/en/function.shuffle.php)
- [shuffle-seed : @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array : @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)


[randomSubsequence]: https://github.com/nodef/extra-array/wiki/randomSubsequence
[subsequences]: https://github.com/nodef/extra-array/wiki/subsequences
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[searchSubsequence]: https://github.com/nodef/extra-array/wiki/searchSubsequence
