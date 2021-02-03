Check if two iterables are equal.

> Similar: [compare], [isEqual].

<br>

```javascript
function isEqual(x, y, fc, fm)
// x:  an iterable
// y:  another iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2];
xiterable.isEqual(x, [1, 2]);
// → true

xiterable.isEqual(x, [11, 12]);
// → false

xiterable.isEqual(x, [11, 12], (a, b) => (a % 10) - (b % 10));
// → true

xiterable.isEqual(x, [11, 12], null, v => v % 10);
// → true
```

<br>
<br>


## References

- [is--equal: @teaegg](https://www.npmjs.com/package/is--equal)
- [shallow-equal: @moroshko](https://www.npmjs.com/package/shallow-equal)


[isEqual]: https://github.com/nodef/extra-iterable/wiki/isEqual
[compare]: https://github.com/nodef/extra-iterable/wiki/compare
