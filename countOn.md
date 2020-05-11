Counts occurrences of values. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [one], [all].

```javascript
array.countOn(x, [fn], [ths]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
// --> Map {value => count}
```

```javascript
const array = require('extra-array');

var x = [1, 1, 2, 2, 4];
array.countOn(x);
// Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = [1, 2, 3, 4];
array.countOn(x, v => v % 2);
// Map(2) { 1 => 2, 0 => 2 }
```

### references

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[one]: https://github.com/nodef/extra-array/wiki/count
[all]: https://github.com/nodef/extra-array/wiki/countOn
[:running:]: https://npm.runkit.com/@extra-array/count-on
[:package:]: https://www.npmjs.com/package/@extra-array/count-on
[:moon:]: https://www.npmjs.com/package/@extra-array/count-on.min
[:vhs:]: https://asciinema.org/a/319342
