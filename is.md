Checks if value is array.

```javascript
array.is(v);
// v: value
// --> true if array
```

```javascript
const array = require('extra-array');

array.is([1, 2]);
// true

array.is([]);
// true

array.is(new Set([1, 2]));
// false
```

### references

- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)
- [Array.prototype.fill(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)
