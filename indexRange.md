Get index range for part of array.

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
function indexRange(x, i, I)
// x: an array
// i: start index (-ve: from right) [0]
// I: end index (-ve: from right) [|x|]
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.indexRange(x, 1);
// → [ 1, 4 ]

array.indexRange(x, 1, -1);
// → [ 1, 3 ]

array.indexRange(x, 1, -10);
// → [ 1, 1 ]
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)


[index]: https://github.com/nodef/extra-array/wiki/index
[indexRange]: https://github.com/nodef/extra-array/wiki/indexRange
[size]: https://github.com/nodef/extra-array/wiki/size
[isEmpty]: https://github.com/nodef/extra-array/wiki/isEmpty
