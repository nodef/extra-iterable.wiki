Get zero-based index for element in iterable.

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
function index(x, i)
// x: an iterable
// i: index (-ve: from right)
```

```javascript
const xiterable = require('extra-iterable');

var x = [2, 4, 6, 8];
xiterable.index(x, 1);
// → 1

xiterable.index(x, -1);
// → 3

xiterable.index(x, -10);
// → 0
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)


[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[size]: https://github.com/nodef/extra-iterable/wiki/size
[isEmpty]: https://github.com/nodef/extra-iterable/wiki/isEmpty
[index]: https://github.com/nodef/extra-iterable/wiki/index
