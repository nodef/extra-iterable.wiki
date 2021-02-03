Get index range for part of iterable.

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
function indexRange(x, i, I)
// x: an iterable
// i: start index (-ve: from right) [0]
// I: end index (-ve: from right) [END]
```

```javascript
const xiterable = require('extra-iterable');

var x = [2, 4, 6, 8];
xiterable.indexRange(x, 1);
// → [1, 4]

xiterable.indexRange(x, 1, -1);
// → [1, 3]

xiterable.indexRange(x, 1, -10);
// → [1, 1]
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)


[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[size]: https://github.com/nodef/extra-iterable/wiki/size
[isEmpty]: https://github.com/nodef/extra-iterable/wiki/isEmpty
[index]: https://github.com/nodef/extra-iterable/wiki/index
