Checks if two arrays are equal.

```javascript
array.isEqual(x, y, [fn]);
// x:  an array
// y:  another array
// fn: compare function (a, b)
// --> true if equal
```

```javascript
const array = require('extra-array');

array.isEqual([1], [1]);
// true

array.isEqual([1, 2], [1, 2]);
// true

array.isEqual([1, 2], [2, 1]);
// false
```

### references

- [is-arrays-equal: @teaegg](https://www.npmjs.com/package/is-arrays-equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)
