Pick an arbitrary infix.

> Similar: [randomInfix], [infixes], [hasInfix], [searchInfix].

<br>

```javascript
function randomInfix(x, n, fr)
// x:  an array
// n:  number of values [-1 ⇒ any]
// fr: random number generator ([0, 1))
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
xarray.randomInfix(x);
// → [ 1, 2 ]

xarray.randomInfix(x, 1);
// → [ 2 ]

xarray.randomInfix(x, 1);
// → [ 3 ]
```


[randomInfix]: https://github.com/nodef/extra-array/wiki/randomInfix
[infixes]: https://github.com/nodef/extra-array/wiki/infixes
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[searchInfix]: https://github.com/nodef/extra-array/wiki/searchInfix
