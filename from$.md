Convert an iterable to array.

> Alternatives: [from], [from$].<br>
> Similar: [from], [fromRange], [fromInvocation], [fromApplication].

<br>

```javascript
function from$(x)
// x: an iterable (updatable if array!)
```

```javascript
const xarray = require('extra-array');

var x = [1, 2].values();
xarray.from$(x);
// → [ 1, 2 ]
```

<br>
<br>


## References

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)
- [Array.from: sugarjs](https://sugarjs.com/docs/#/ES6/Array/from)


[from]: https://github.com/nodef/extra-array/wiki/from
[fromRange]: https://github.com/nodef/extra-array/wiki/fromRange
[fromApplication]: https://github.com/nodef/extra-array/wiki/fromApplication
[from$]: https://github.com/nodef/extra-array/wiki/from$
[fromInvocation]: https://github.com/nodef/extra-array/wiki/fromInvocation
