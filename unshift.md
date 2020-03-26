Adds values to the start.
> Alternatives: [default], [update].<br>
> Similar: [push], [pop], [shift], [unshift].

```javascript
array.unshift(x, ...vs);
// x:  an array
// vs: values to add
// --> unshifted
```

```javascript
const array = require('extra-array');

array.unshift([3, 4], 2);
// [ 2, 3, 4 ]

array.unshift([3, 4], 1, 2);
// [ 1, 2, 3, 4 ]
```

### references

- [Array.prototype.unshift(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift)
- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)

[default]: https://github.com/nodef/extra-array/wiki/unshift
[update]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift
[push]: https://github.com/nodef/extra-array/wiki/push
[pop]: https://github.com/nodef/extra-array/wiki/pop
[shift]: https://github.com/nodef/extra-array/wiki/shift
[unshift]: https://github.com/nodef/extra-array/wiki/unshift
