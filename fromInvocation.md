Generate array from repeated function invocation.

> Alternatives: [from], [from$].<br>
> Similar: [from], [fromRange], [fromInvocation], [fromApplication].

<br>

```javascript
function fromInvocation(fn, n)
// fn: function
// n:  number of values
```

```javascript
const xarray = require('extra-array');

var n = 0;
xarray.fromInvocation(() => ++n, 4);
// → [ 1, 2, 3, 4 ]
```

<br>
<br>


## References

- [Data.List.iterate() : Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:iterate)


[from]: https://github.com/nodef/extra-array/wiki/from
[fromRange]: https://github.com/nodef/extra-array/wiki/fromRange
[fromApplication]: https://github.com/nodef/extra-array/wiki/fromApplication
[from$]: https://github.com/nodef/extra-array/wiki/from$
[fromInvocation]: https://github.com/nodef/extra-array/wiki/fromInvocation
