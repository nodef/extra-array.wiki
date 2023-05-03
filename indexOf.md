Find first index of a value.

> Alternatives: [indexOf], [lastIndexOf].<br>
> Similar: [search], [indexOf], [isValue], [includes].

<br>

```javascript
function indexOf(x, v, i)
// x: an array
// v: search value
// i: begin index [0]
```

```javascript
const xarray = require('extra-array');

var x = [1, 2, 3, 2, 5];
xarray.indexOf(x, 2);
// → 1      ^

var x = [1, 2, 3, 2, 5];
xarray.indexOf(x, 2, 2);
// → 3            ^
```

<br>
<br>


## References

- [List-Extra.elemIndex() : Elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [Array.indexOf() : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)
- [_.indexOf() : Lodash](https://lodash.com/docs/4.17.15#indexOf)
- [Array.indexOf() : Sugar.js](https://sugarjs.com/docs/#/ES5/Array/indexOf)


[indexOf]: https://github.com/nodef/extra-array/wiki/indexOf
[lastIndexOf]: https://github.com/nodef/extra-array/wiki/lastIndexOf
[search]: https://github.com/nodef/extra-array/wiki/search
[isValue]: https://github.com/nodef/extra-array/wiki/isValue
[includes]: https://github.com/nodef/extra-array/wiki/includes
