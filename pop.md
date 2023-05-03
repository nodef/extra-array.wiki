Remove last value.

> Alternatives: [pop], [pop$].<br>
> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
function pop(x)
// x: an array
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
xarray.pop(x);
// → [ 1, 2 ]

var x = [1, 2, 3, 4];
xarray.pop(x);
// → [ 1, 2, 3 ]
```

<br>
<br>


## References

- [Array.prototype.pop() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop)
- [std::list::pop_back() : cppreference.com](https://en.cppreference.com/w/cpp/container/list/pop_back)
- [immutable-iterable-prototype() : @azu](https://github.com/azu/immutable-iterable-prototype)


[pop]: https://github.com/nodef/extra-array/wiki/pop
[pop$]: https://github.com/nodef/extra-array/wiki/pop$
[push]: https://github.com/nodef/extra-array/wiki/push
[shift]: https://github.com/nodef/extra-array/wiki/shift
[unshift]: https://github.com/nodef/extra-array/wiki/unshift
