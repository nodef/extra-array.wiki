Returns evenly spaced values within given interval.

```javascript
array.range(v, V, [stp]);
// v:   start of interval
// V:   end of interval (excluding)
// stp: spacing between values (1)
```

```javascript
const array = require('extra-array');

array.range(0, 5);
// [0, 1, 2, 3, 4]

array.range(0, 5, 2);
// [0, 2, 4];

array.range(0, -5, -2);
// [0, -2, -4];
```

### references

- [range(): Pyhton](https://docs.python.org/3/library/functions.html#func-range)
