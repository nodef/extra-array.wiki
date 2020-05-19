Gets values from middle. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [default], [update].<br>
> Similar: [left], [middle], [right].

```javascript
array.middle(x, [i], [n]);
// x: an array
// i: start index (0)
// n: number of values (1)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.middle(x, 1, 1);
// [ 2 ]

array.middle(x, 1, 2);
// [ 2, 3 ]
```

### references

- [MID$: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Function/MID_.htm)
- [Strings.Mid: Visual Basic](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.strings.mid?view=netframework-4.8)
- [Mid: Visual Basic for Applications](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/mid-function)

[default]: https://github.com/nodef/extra-array/wiki/middle
[update]: https://github.com/nodef/extra-array/wiki/middle$
[left]: https://github.com/nodef/extra-array/wiki/left
[middle]: https://github.com/nodef/extra-array/wiki/middle
[right]: https://github.com/nodef/extra-array/wiki/right
[:running:]: https://npm.runkit.com/@extra-array/middle
[:package:]: https://www.npmjs.com/package/@extra-array/middle
[:moon:]: https://www.npmjs.com/package/@extra-array/middle.min
[:vhs:]: https://asciinema.org/a/319396
[:ledger:]: https://unpkg.com/@extra-array/middle/
