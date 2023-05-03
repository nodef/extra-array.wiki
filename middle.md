Get values from middle.

> Similar: [left], [middle], [right].

<br>

```javascript
function middle(x, i, n)
// x: an array
// i: begin index
// n: number of values [1]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
xarray.middle(x, 1, 1);
// → [ 2 ]

xarray.middle(x, 1, 2);
// → [ 2, 3 ]
```

<br>
<br>


## References

- [MID$() : QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Function/MID_.htm)
- [Strings.Mid() : Visual Basic](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.strings.mid?view=netframework-4.8)
- [Mid() : Visual Basic for Applications](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/mid-function)


[middle]: https://github.com/nodef/extra-array/wiki/middle
[left]: https://github.com/nodef/extra-array/wiki/left
[right]: https://github.com/nodef/extra-array/wiki/right
