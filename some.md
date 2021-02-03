Check if any value satisfies a test.

> Similar: [some], [every].

<br>

```javascript
function some(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, -3, -4];
xiterable.some(x, v => v > 10);
// → false

xiterable.some(x, v => v < 0);
// → true
```

<br>
<br>


## References

- [Array.prototype.some: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some)
- [any: Python](https://docs.python.org/3/library/functions.html#any)


[every]: https://github.com/nodef/extra-iterable/wiki/every
[some]: https://github.com/nodef/extra-iterable/wiki/some
