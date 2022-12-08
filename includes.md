Check if array has a value.

> Similar: [search], [indexOf], [isValue], [includes].

<br>

```javascript
function includes(x, v, i)
// x: an array
// v: search value
// i: start index [0]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, -3];
xarray.includes(x, 3);
// → false

xarray.includes(x, -3);
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [Array.includes: sugarjs](https://sugarjs.com/docs/#/ES7/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)


[search]: https://github.com/nodef/extra-array/wiki/search
[indexOf]: https://github.com/nodef/extra-array/wiki/indexOf
[isValue]: https://github.com/nodef/extra-array/wiki/isValue
[includes]: https://github.com/nodef/extra-array/wiki/includes
