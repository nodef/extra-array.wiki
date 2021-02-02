Sets value at index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [set], [set$], [setPath$].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
array.set$(x, i, v);
// x: an array (updated)
// i: index
// v: value
// --> x
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.set$(x, 1, 40);
// [ 2, 40, 6, 8 ]

x;
// [ 2, 40, 6, 8 ]

var x = [2, 4, 6, 8];
array.set$(x, 3, 80);
// [ 2, 4, 6, 80 ]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[:running:]: https://npm.runkit.com/@extra-array/set-update
[:package:]: https://www.npmjs.com/package/@extra-array/set-update
[:moon:]: https://www.npmjs.com/package/@extra-array/set-update.min
[:ledger:]: https://unpkg.com/@extra-array/set-update/
[set]: https://github.com/nodef/extra-array/wiki/set
[set$]: https://github.com/nodef/extra-array/wiki/set$
[get]: https://github.com/nodef/extra-array/wiki/get
[:vhs:]: https://asciinema.org/a/332125
[remove]: https://github.com/nodef/extra-array/wiki/remove
[setPath$]: https://github.com/nodef/extra-array/wiki/setPath$
