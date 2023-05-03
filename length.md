Find the length of an array.

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
function length(x, i, I)
// x: an array
// i: begin ±index [0]
// I: end ±index (exclusive) [X]
```

```javascript
const xarray = require('extra-array');

var x = [2, 4, 6, 8];
xarray.length(x);
// → 4

xarray.length(x, 1);
// → 3

xarray.length(x, 1, 3);
// → 2
```

<br>
<br>


## References

- [Array.slice() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [Array.length : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
- [std::list::size() : cppreference.com](https://en.cppreference.com/w/cpp/container/list/size)


[index]: https://github.com/nodef/extra-array/wiki/index
[indexRange]: https://github.com/nodef/extra-array/wiki/indexRange
[size]: https://github.com/nodef/extra-array/wiki/size
[isEmpty]: https://github.com/nodef/extra-array/wiki/isEmpty
