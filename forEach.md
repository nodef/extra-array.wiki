Call a function for each value.

<br>

```javascript
function forEach(x, fp)
// x:  an array
// fp: process function (v, i, x)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, -3, -4];
xarray.forEach(x, v => console.log(v));
// → 1
// → 2
// → -3
// → -4
```

<br>
<br>


## References

- [Array.forEach() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [array_walk() : PHP](https://www.php.net/manual/en/function.array-walk.php)
- [Array.forEach() : Sugar.js](https://sugarjs.com/docs/#/ES5/Array/forEach)
- [foreach : @manuelstofer](https://www.npmjs.com/package/foreach)
