Add values to the start!

> Alternatives: [unshift], [unshift$].<br>
> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
function unshift$(x, ...vs)
// x:  an array (updated!)
// vs: values to add
```

```javascript
const xarray = require('extra-array');

var x = [3, 4];
xarray.unshift$(x, 2);
// → [ 2, 3, 4 ]

x;
// → [ 2, 3, 4 ]

var x = [3, 4];
xarray.unshift$(x, 1, 2);
// → [ 1, 2, 3, 4 ]
```

<br>
<br>


## References

- [Array.unshift() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift)
- [array_unshift() : PHP](https://www.php.net/manual/en/function.array-unshift.php)
- [Array.unshift() : Ruby](https://ruby-doc.org/core-2.5.0/Array.html#method-i-unshift)
- [immutable-iterable-prototype : @azu](https://github.com/azu/immutable-iterable-prototype)


[unshift]: https://github.com/nodef/extra-array/wiki/unshift
[unshift$]: https://github.com/nodef/extra-array/wiki/unshift$
[push]: https://github.com/nodef/extra-array/wiki/push
[pop]: https://github.com/nodef/extra-array/wiki/pop
[shift]: https://github.com/nodef/extra-array/wiki/shift
