Builds array from a seed value (dual to foldr).

```javascript
array.unfoldr(x, fn, v);
// fn: unreduce fn (v, i, x)
// v:  initial value of accumulator
// --> built array
```

```javascript
const array = require('extra-array');

array.unfoldr(v => v===0? undefined : [v, v-1], 10);
// [ 10, 9, 8, 7, 6, 5, 4, 3, 2, 1 ]
```

### references

- [Data.List.unfoldr: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:unfoldr)
