Check if all values satisfy a test.

> Similar: [some], [every].

<br>

```javascript
function every(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, -3, -4];
xiterable.every(x, v => v > 0);
// → false

xiterable.every(x, v => v > -10);
// → true
```

<br>
<br>


## References

- [Array.prototype.every: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
- [all: Python](https://docs.python.org/3/library/functions.html#all)


[every]: https://github.com/nodef/extra-iterable/wiki/every
[some]: https://github.com/nodef/extra-iterable/wiki/some
