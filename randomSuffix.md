Pick an arbitrary suffix.

> Similar: [randomSuffix], [suffixes], [hasSuffix].

<br>

```javascript
function randomSuffix(x, n, fr)
// x:  an array
// n:  number of values [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
xarray.randomSuffix(x);
// → [ 2, 3 ]

xarray.randomSuffix(x, 1);
// → [ 3 ]

xarray.randomSuffix(x, -1);
// → [ 2, 3 ]
```


[randomSuffix]: https://github.com/nodef/extra-array/wiki/randomSuffix
[suffixes]: https://github.com/nodef/extra-array/wiki/suffixes
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
