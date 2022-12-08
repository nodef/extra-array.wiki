Obtain all index-value pairs.

> Similar: [keys], [values], [entries].

<br>

```javascript
function entries(x)
// x: an array
```

```javascript
const xarray = require('extra-array');

var x = ["A", "B", "C"];
[...xarray.entries(x)];
// → [ [ 0, "A" ], [ 1, "B" ], [ 2, "C" ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)


[keys]: https://github.com/nodef/extra-array/wiki/keys
[values]: https://github.com/nodef/extra-array/wiki/values
[entries]: https://github.com/nodef/extra-array/wiki/entries
