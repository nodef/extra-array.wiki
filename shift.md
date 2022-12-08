Remove first value.

> Alternatives: [shift], [shift$].<br>
> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
function shift(x)
// x: an array
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
xarray.shift(x);
// → [ 2, 3 ]

var x = [1, 2, 3, 4];
xarray.shift(x);
// → [ 2, 3, 4 ]
```

<br>
<br>


## References

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)


[shift]: https://github.com/nodef/extra-array/wiki/shift
[shift$]: https://github.com/nodef/extra-array/wiki/shift$
[push]: https://github.com/nodef/extra-array/wiki/push
[pop]: https://github.com/nodef/extra-array/wiki/pop
[unshift]: https://github.com/nodef/extra-array/wiki/unshift
