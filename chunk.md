Splits array into chunks of given size.

```javascript
array.chunk(x, [n]);
// x: an array
// n: chunk size (1)
// --> chunks
```

```javascript
const array = require('extra-array');

array.chunk([1, 2, 3, 4], 2);
// [ [ 1, 2 ], [ 3, 4 ] ]

array.chunk([1, 2, 3, 4, 5], 2);
// [ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]

array.chunk([1, 2, 3, 4, 5], 3);
// [ [ 1, 2, 3 ], [ 4, 5 ] ]
```

### references

- [_.chunk: lodash](https://lodash.com/docs/4.17.15#chunk)
- [array_chunk: PHP](https://www.php.net/manual/en/function.array-chunk.php)
