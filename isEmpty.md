Check if an array is empty.

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
function isEmpty(x)
// x: an array
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3];
xarray.isEmpty(x);
// → false

var x = [];
xarray.isEmpty(x);
// → true
```

<br>
<br>


## References

- [Data.List.null() : Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty() : Elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)
- [Array.isEmpty() : Sugar.js](https://sugarjs.com/docs/#/Array/isEmpty)
- [std::list::empty() : cppreference.com](https://en.cppreference.com/w/cpp/container/list/empty)


[index]: https://github.com/nodef/extra-array/wiki/index
[indexRange]: https://github.com/nodef/extra-array/wiki/indexRange
[size]: https://github.com/nodef/extra-array/wiki/size
[isEmpty]: https://github.com/nodef/extra-array/wiki/isEmpty
