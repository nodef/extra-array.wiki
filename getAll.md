Gets value at indices (+ve, -ve).

```javascript
array.getAll(x, is);
// x:  an array
// is: indices (-ve: from right)
// --> [...values]
```

```javascript
const array = require('extra-array');

var a = [2, 4, 6, 8];
array.get(a, 0);
// 2

array.get(a, 1);
// 4

array.get(a, -1);
// 8
```

### references

- [ArrayList.get(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
