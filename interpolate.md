Estimate new values between existing ones.

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
function interpolate(x, fc)
// x:  an array
// fc: combine function (a, b)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
xarray.interpolate(x, (a, b) => (a + b)/2);
// → [ 1, 1.5, 2, 2.5, 3 ]
```


[interleave]: https://github.com/nodef/extra-array/wiki/interleave
[intermix]: https://github.com/nodef/extra-array/wiki/intermix
[interpolate]: https://github.com/nodef/extra-array/wiki/interpolate
[intersperse]: https://github.com/nodef/extra-array/wiki/intersperse
