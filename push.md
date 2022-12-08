Add value to the end.

> Alternatives: [push], [push$].<br>
> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
function push(x, ...vs)
// x:  an array
// vs: values to add
```

```javascript
const xarray = require('extra-array');

var x = [1, 2];
xarray.push(x, 3);
// → [ 1, 2, 3 ]

xarray.push(x, 3, 4);
// → [ 1, 2, 3, 4 ]
```

<br>
<br>


## References

- [Array.prototype.push() : MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
- [std::list::push_back() : cppreference.com](https://en.cppreference.com/w/cpp/container/list/push_back)
- [immutable-iterable-prototype : @azu](https://github.com/azu/immutable-iterable-prototype)


[push]: https://github.com/nodef/extra-array/wiki/push
[push$]: https://github.com/nodef/extra-array/wiki/push$
[pop]: https://github.com/nodef/extra-array/wiki/pop
[shift]: https://github.com/nodef/extra-array/wiki/shift
[unshift]: https://github.com/nodef/extra-array/wiki/unshift
