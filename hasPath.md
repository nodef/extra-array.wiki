Check if nested array has a path.

> Alternatives: [hasValue], [hasPrefix], [hasSuffix], [hasInfix], [hasSubsequence], [hasPermutation], [hasPath].<br>
> Similar: [hasPath], [getPath], [setPath$], [removePath$].

<br>

```javascript
function hasPath(x, p)
// x: a nested array
// p: path
```

```javascript
const xarray = require('extra-array');

var x = [[2, 4], 6, 8];
xarray.hasPath(x, [1]);
// → true

xarray.hasPath(x, [0, 1]);
// → true

xarray.hasPath(x, [0, 1, 2]);
// → false
```

<br>
<br>


## References

- [ArrayList.get() : Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth() : Lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at() : Sugar.js](https://sugarjs.com/docs/#/Array/at)


[hasValue]: https://github.com/nodef/extra-array/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-array/wiki/hasPrefix
[hasSuffix]: https://github.com/nodef/extra-array/wiki/hasSuffix
[hasInfix]: https://github.com/nodef/extra-array/wiki/hasInfix
[hasSubsequence]: https://github.com/nodef/extra-array/wiki/hasSubsequence
[hasPermutation]: https://github.com/nodef/extra-array/wiki/hasPermutation
[hasPath]: https://github.com/nodef/extra-array/wiki/hasPath
[getPath]: https://github.com/nodef/extra-array/wiki/getPath
[setPath$]: https://github.com/nodef/extra-array/wiki/setPath$
[removePath$]: https://github.com/nodef/extra-array/wiki/removePath$
