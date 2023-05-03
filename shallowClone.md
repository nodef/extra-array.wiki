Shallow clone an array.

> Alternatives: [shallowClone], [deepClone].

<br>

```javascript
function shallowClone(x)
// x: an array
```

<br>

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, [4, 5]];
var y = xarray.shallowClone(x);
// → [ 1, 2, 3, [ 4, 5 ] ]  (y shallow cloned)

y[1] = 0; y;
// → [ 1, 0, 3, [ 4, 5 ] ]  (y modified)

x;
// → [ 1, 2, 3, [ 4, 5 ] ]  (x not modified)

y[3][0] = 0; y;
// → [ 1, 0, 3, [ 0, 5 ] ]  (y modified)

x;
// → [ 1, 2, 3, [ 0, 5 ] ]  (x modified)
```

<br>
<br>


## References

- [structuredClone() global function - Web APIs : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/structuredClone)


[shallowClone]: https://github.com/nodef/extra-array/wiki/shallowClone
[deepClone]: https://github.com/nodef/extra-array/wiki/deepClone
