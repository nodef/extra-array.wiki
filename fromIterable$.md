Convert an iterable to array!

> Alternatives: [fromIterable], [fromIterable$].<br>
> Similar: [fromIterable], [fromRange], [fromInvocation], [fromApplication].

<br>

```javascript
function fromIterable$(x)
// x: an iterable (updatable if array!)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2].values();
xarray.fromIterable$(x);
// → [ 1, 2 ]
```

<br>
<br>


## References

- [Symbol.iterator : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)
- [Array.from() : Sugar.js](https://sugarjs.com/docs/#/ES6/Array/from)


[fromIterable]: https://github.com/nodef/extra-array/wiki/fromIterable
[fromRange]: https://github.com/nodef/extra-array/wiki/fromRange
[fromApplication]: https://github.com/nodef/extra-array/wiki/fromApplication
[fromIterable$]: https://github.com/nodef/extra-array/wiki/fromIterable$
[fromInvocation]: https://github.com/nodef/extra-array/wiki/fromInvocation
