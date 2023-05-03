Check if value is an array.

<br>

```javascript
function is(v)
// v: a value
```

```javascript
const xarray = require('extra-array');

xarray.is([1, 2]);
// → true

xarray.is([]);
// → true

xarray.is(new Set([1, 2]));
// → false
```

<br>
<br>


## References

- [Array.isArray() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray() : Sugar.js](https://sugarjs.com/docs/#/ES5/Array/isArray)
