Repeat an iterable given times.

> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
function repeat(x, n)
// x: an iterable
// n: times [-1 ⇒ Inf]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2];
[...xiterable.repeat(x, 2)];
// → [1, 2, 1, 2]

[...xiterable.repeat(x, 3)];
// → [1, 2, 1, 2, 1, 2]
```

<br>
<br>


## References

- [String.prototype.repeat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/repeat)
- [Collections.nCopies: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#xiterable.nCopies(int,%20T))


[cycle]: https://github.com/nodef/extra-iterable/wiki/cycle
[rotate]: https://github.com/nodef/extra-iterable/wiki/rotate
[reverse]: https://github.com/nodef/extra-iterable/wiki/reverse
[repeat]: https://github.com/nodef/extra-iterable/wiki/repeat
