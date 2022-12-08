Move part of array within.

> Alternatives: [moveWithin], [moveWithin$].<br>
> Similar: [copy], [copyWithin], [moveWithin].

<br>

```javascript
function moveWithin$(x, j, i, I)
// x: an array (updated!)
// j: write index [0]
// i: read start index [0]
// I: read end index [|x|]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5, 6];
xarray.moveWithin$(x, 0, 1, 3);
// → [ 2, 3, 1, 4, 5, 6 ] (2,3 to left)

x;
// → [ 2, 3, 1, 4, 5, 6 ]

var x = [1, 2, 3, 4, 5, 6];
xarray.moveWithin$(x, 6, 3, 5);
// → [ 1, 2, 3, 6, 4, 5 ] (4,5 to right)
```

<br>
<br>


## References

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)
- [array-move: @sindresorhus](https://www.npmjs.com/package/array-move)


[moveWithin]: https://github.com/nodef/extra-array/wiki/moveWithin
[moveWithin$]: https://github.com/nodef/extra-array/wiki/moveWithin$
[copy]: https://github.com/nodef/extra-array/wiki/copy
[copyWithin]: https://github.com/nodef/extra-array/wiki/copyWithin
