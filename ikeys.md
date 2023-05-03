List all indices.

> Alternatives: [ikeys], [keys].<br>
> Similar: [keys], [values], [entries].

<br>

```javascript
function ikeys(x)
// x: an array
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
[...xarray.ikeys(x)];
// → [ 0, 1, 2 ]
```

<br>
<br>


## References

- [Array.keys() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/keys)


[keys]: https://github.com/nodef/extra-array/wiki/keys
[values]: https://github.com/nodef/extra-array/wiki/values
[entries]: https://github.com/nodef/extra-array/wiki/entries
[ikeys]: https://github.com/nodef/extra-array/wiki/ikeys
