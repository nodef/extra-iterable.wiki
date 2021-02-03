Find the length of an iterable.

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
function length(x, i, I)
// x: an iterable
// i: start index [0]
// I: end index [END]
```

```javascript
const xiterable = require('extra-iterable');

var x = [2, 4, 6, 8];
xiterable.length(x);
// → 4

xiterable.length(x, 1);
// → 3

xiterable.length(x, 1, 3);
// → 2
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)


[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[isEmpty]: https://github.com/nodef/extra-iterable/wiki/isEmpty
[size]: https://github.com/nodef/extra-iterable/wiki/size
[index]: https://github.com/nodef/extra-iterable/wiki/index
