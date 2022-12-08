Copy part of array within.

> Alternatives: [copyWithin], [copyWithin$].<br>
> Similar: [copy], [copyWithin], [moveWithin].

<br>

```javascript
function copyWithin(x, j, i, I)
// x: an array
// j: write index [0]
// i: read start index [0]
// I: read end index [|x|]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.copyWithin(x, 3);
// → [ 1, 2, 3, 1, 2 ]

xarray.copyWithin(x, 3, 1);
// → [ 1, 2, 3, 2, 3 ]

xarray.copyWithin(x, 3, 1, 2);
// → [ 1, 2, 3, 2, 5 ]
```

<br>
<br>


## References

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)


[copyWithin]: https://github.com/nodef/extra-array/wiki/copyWithin
[copyWithin$]: https://github.com/nodef/extra-array/wiki/copyWithin$
[copy]: https://github.com/nodef/extra-array/wiki/copy
[moveWithin]: https://github.com/nodef/extra-array/wiki/moveWithin
