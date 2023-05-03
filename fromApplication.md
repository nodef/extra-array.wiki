Generate array from repeated function application.

> Alternatives: [from], [from$].<br>
> Similar: [from], [fromRange], [fromInvocation], [fromApplication].

<br>

```javascript
function fromApplication(fm, v, n)
// fm: map function (v, i)
// v:  start value
// n:  number of values
```

```javascript
const xarray = require('extra-array');

xarray.fromApplication(v => v+2, 2, 4);
// → [ 2, 4, 6, 8 ]

xarray.fromApplication(v => v*2, 2, 4);
// → [ 2, 4, 8, 16 ]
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
