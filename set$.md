Sets value at index (+ve, -ve).

```javascript
array.set$(x, i, v);
// x: an array (updated)
// i: index (-ve: from right)
// v: value
// --> x
```

```javascript
const array = require('extra-array');

var a = [2, 4, 6, 8];
array.set$(a, 1, -4);
// [2, -4, 6, 8]

a;
// [2, -4, 6, 8]
```

### references

- [List.set(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))
