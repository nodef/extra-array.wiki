Resize an array to given length!

<br>

```javascript
function resize$(x, n, vd)
// x:  an array
// n:  new length
// vd: default value
```

<br>

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4, 5];
xarray.resize$(x, 3, 0);
console.log(x);
// → [ 1, 2, 3 ]

var x = [1, 2, 3, 4, 5];
xarray.resize$(x, 7, 0);
console.log(x);
// → [ 1, 2, 3, 4, 5, 0, 0 ]
```

<br>
<br>


## References

- [std::vector::resize() : cppreference.com](https://en.cppreference.com/w/cpp/container/vector/resize)


[resize$]: https://github.com/nodef/extra-array/wiki/resize$
