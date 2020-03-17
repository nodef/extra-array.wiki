Removes duplicate elements.

```javascript
array.unique(x, [fn]);
// x:  an array
// fn: compare function (a, b)
// --> unique values
```

```javascript
const array = require('extra-array');

array.unfoldr(v => v===0? undefined : [v, v-1], 10);
// [ 10, 9, 8, 7, 6, 5, 4, 3, 2, 1 ]
```

### references

- [Data.List.unfoldr: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:unfoldr)
