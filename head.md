Get first value.

> Similar: [head], [tail], [init], [last].

<br>

```javascript
function head(x, vd?)
// x:  an array
// vd: default value
```

```javascript
const array = require('extra-array');

array.head([1, 2, 3]);
// → 1

array.head([], -1);
// → -1
```

<br>
<br>


## References

- [Data.List.head: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:head)
- [_.head: lodash](https://lodash.com/docs/4.17.15#head)
- [Array.first: sugarjs](https://sugarjs.com/docs/#/Array/first)


[head]: https://github.com/nodef/extra-array/wiki/head
[tail]: https://github.com/nodef/extra-array/wiki/tail
[init]: https://github.com/nodef/extra-array/wiki/init
[last]: https://github.com/nodef/extra-array/wiki/last
