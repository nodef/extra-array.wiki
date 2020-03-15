Returns evenly spaced values within given interval.

```javascript
array.linspace(v, V, [n]);
// v: start of interval
// V: end of interval
// n: no. of values in between (100)
```

```javascript
const array = require('extra-array');

array.linspace(0, 5);
// [0, 1, 2, 3, 4]

array.linspace(0, 5, 2);
// [0, 2, 4];

array.linspace(0, -5, -2);
// [0, -2, -4];
```

### references

- [range(): Pyhton](https://docs.python.org/3/library/functions.html#func-range)
[linspace()]: https://in.mathworks.com/help/matlab/ref/linspace.html
