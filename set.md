Sets value at index (+ve, -ve).

```javascript
array.set(x, i, v);
// x: an array
// i: index (-ve: from right)
// v: value
// --> set array
```

```javascript
const array = require('extra-array');

var a = [2, 4, 6, 8];
array.set(a, 0, -2);
// [-2, 4, 6, 8]

array.set(a, 1, -4);
// [2, -4, 6, 8]

array.set(a, -1, -8);
// [2, 4, 6, -8]
```

### references

- [ArrayList.set(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#set(int,%20E))
