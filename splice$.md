Remove or replace existing values!

> Alternatives: [splice], [splice$].

<br>

```javascript
function splice$(x, i, n, ...vs)
// x:  an array (updated!)
// i:  remove index
// n:  number of values to remove [rest]
// vs: values to insert
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.splice$(x, 2);
// → [ 1, 2 ]

x;
// → [ 1, 2 ]

var x = [1, 2, 3, 4, 5];
xarray.splice$(x, 2, 2);
// → [ 1, 2, 5 ]

var x = [1, 2, 3, 4, 5];
xarray.splice$(x, 2, 2, 30, 40);
// → [ 1, 2, 30, 40, 5 ]
```

<br>
<br>


## References

- [Array.splice() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [Array.removeAt() : Sugar.js](https://sugarjs.com/docs/#/Array/removeAt)
- [Array.insert() : Sugar.js](https://sugarjs.com/docs/#/Array/insert)
- [immutable-iterable-prototype : @azu](https://github.com/azu/immutable-iterable-prototype)


[splice]: https://github.com/nodef/extra-array/wiki/splice
[splice$]: https://github.com/nodef/extra-array/wiki/splice$
