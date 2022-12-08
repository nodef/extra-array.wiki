Pick an arbitrary prefix.

> Similar: [randomPrefix], [prefixes], [hasPrefix].

<br>

```javascript
function randomPrefix(x, n, fr)
// x:  an array
// n:  number of values [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
xarray.randomPrefix(x);
// → [ 1, 2 ]

xarray.randomPrefix(x, 1);
// → [ 1 ]

xarray.randomPrefix(x, -1);
// → [ 1, 2 ]
```


[randomPrefix]: https://github.com/nodef/extra-array/wiki/randomPrefix
[prefixes]: https://github.com/nodef/extra-array/wiki/prefixes
[hasPrefix]: https://github.com/nodef/extra-array/wiki/hasPrefix
