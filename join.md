Join values together into a string.

> Similar: [concat], [join].

<br>

```javascript
function join(x, sep)
// x:   an array
// sep: separator [,]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2];
xarray.join(x);
// → "1,2"

xarray.join(x, " : ");
// → "1 : 2"
```

<br>
<br>


## References

- [Array.join() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
- [_.join() : Lodash](https://lodash.com/docs/4.17.15#join)


[concat]: https://github.com/nodef/extra-array/wiki/concat
[join]: https://github.com/nodef/extra-array/wiki/join
