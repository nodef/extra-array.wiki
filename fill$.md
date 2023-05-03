Fill with given value!

> Alternatives: [fill], [fill$].

<br>

```javascript
function fill$(x, v, i, I)
// x: an array (updated!)
// v: value
// i: begin index [0]
// I: end index [|x|]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 4];
xarray.fill$(x, 2);
// → [ 2, 2, 2, 2 ]

x;
// → [ 2, 2, 2, 2 ]

var x = [1, 2, 3, 4];
xarray.fill$(x, 2, 1);
// → [ 1, 2, 2, 2 ]

var x = [1, 2, 3, 4];
xarray.fill$(x, 2, 1, 3);
// → [ 1, 2, 2, 4 ]
```

<br>
<br>


## References

- [Array.fill() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)
- [_.fill() : Lodash](https://lodash.com/docs/4.17.15#fill)
- [immutable-iterable-prototype : @azu](https://github.com/azu/immutable-iterable-prototype)


[fill]: https://github.com/nodef/extra-array/wiki/fill
[fill$]: https://github.com/nodef/extra-array/wiki/fill$
