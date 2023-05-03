Break array considering indices as separator.

> Alternatives: [split], [splitAt].<br>
> Similar: [cut], [split], [group].

<br>

```javascript
function splitAt(x, is)
// x:  an array
// is: indices (sorted)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 2, 3, 5, 4, 4, 7];
xarray.splitAt(x, [1, 2, 5, 6]);
// → [ [ 1 ], [ 3, 5 ], [ 7 ] ]

var x = [2, 4, 5, 6, 8];
xarray.splitAt(x, [0, 1, 3, 4]);
// → [ [ 5 ] ]
```

<br>
<br>


## References

- [String.split() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)
- [String.split() : Java](https://docs.oracle.com/javase/7/docs/api/java/lang/String.html#split(java.lang.String))
- [String.Split() : C#](https://docs.microsoft.com/en-us/dotnet/api/system.string.split?view=netcore-3.1)
- [explode() : PHP](https://www.php.net/manual/en/function.explode.php)


[split]: https://github.com/nodef/extra-array/wiki/split
[splitAt]: https://github.com/nodef/extra-array/wiki/splitAt
[cut]: https://github.com/nodef/extra-array/wiki/cut
[group]: https://github.com/nodef/extra-array/wiki/group
