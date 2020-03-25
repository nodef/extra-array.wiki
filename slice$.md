Keeps only the selected region.
> Alternatives: [default], [update].

```javascript
array.slice$(x, [i], [I]);
// x: an array (updated)
// i: start index (0)
// I: end index   (x.length)
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.slice$(x, 2);
// [3, 4, 5]

x;
// [3, 4, 5]

var x = [1, 2, 3, 4, 5];
array.slice$(x, 2, 4);
// [3, 4]
```

### references

- [Array.prototype.slice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[default]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice
[update]: https://github.com/nodef/extra-array/wiki/slice$
