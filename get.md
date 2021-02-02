Gets value at index.
[:package:](https://www.npmjs.com/package/@extra-array/get)
[:smiley_cat:](https://github.com/orgs/nodef/packages?repo_name=extra-array)
[:running:](https://npm.runkit.com/@extra-array/get)
[:vhs:](https://asciinema.org/a/332058)
[:moon:](https://www.npmjs.com/package/@extra-array/get.min)
[:scroll:](https://unpkg.com/@extra-array/get/)
[:newspaper:](https://nodef.github.io/extra-array/)
[:blue_book:](https://github.com/nodef/extra-array/wiki/)

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
array.get(x, i);
// x: an array
// i: index (-ve: from right)
```

```javascript
const array = require("extra-array");

var x = [2, 4, 6, 8];
array.get(x, 1);
// 4

array.get(x, 3);
// 8
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)

[get]: https://github.com/nodef/extra-array/wiki/get
[getAll]: https://github.com/nodef/extra-array/wiki/getAll
[set]: https://github.com/nodef/extra-array/wiki/set
[remove]: https://github.com/nodef/extra-array/wiki/remove
[getPath]: https://github.com/nodef/extra-array/wiki/getPath
