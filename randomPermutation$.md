Pick an arbitrary permutation!

> Alternatives: [randomPermutation], [randomPermutation$].<br>
> Similar: [randomPermutation], [permutations], [hasPermutation].

<br>

```javascript
function randomPermutation$(x, n, fr)
// x:  an array (updated!)
// n:  number of values [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.randomPermutation$(x, 5);
// → [ 2, 4, 5, 1, 3 ]

x;
// → [ 2, 4, 5, 1, 3 ]

var x = [1, 2, 3, 4, 5];
xarray.randomPermutation$(x, 5);
// → [ 5, 3, 1, 2, 4 ]

var x = [1, 2, 3, 4, 5];
xarray.randomPermutation$(x, 3);
// → [ 5, 3, 1 ]
```

<br>
<br>


## References

- [shuffle() : PHP](https://www.php.net/manual/en/function.shuffle.php)
- [Array.shuffle() : Sugar.js](https://sugarjs.com/docs/#/Array/shuffle)
- [shuffle-seed : @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-array : @pazguille](https://www.npmjs.com/package/shuffle-array)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)


[randomPermutation]: https://github.com/nodef/extra-array/wiki/randomPermutation
[randomPermutation$]: https://github.com/nodef/extra-array/wiki/randomPermutation$
[permutations]: https://github.com/nodef/extra-array/wiki/permutations
[hasPermutation]: https://github.com/nodef/extra-array/wiki/hasPermutation
