Breaks array into values, by map.

```javascript
array.partitionOn(x, [fn], [ths]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
// --> {key => [...values]}
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.partitionOn(x, v => v % 2 == 0);
// write here

var x = [1, 2, 3, 4, 5];
array.partitionOn(x, v => v % 2 == 1);
// write here
```

### references

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)
