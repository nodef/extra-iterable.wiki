Reverse the values.

> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
function reverse(x)
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
[...xiterable.reverse(x)];
// → [4, 3, 2, 1]
```

<br>
<br>


## References

- [Array.prototype.reverse: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reverse)
- [Collections.reverse: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#xiterable.reverse(java.util.List))
- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)


[cycle]: https://github.com/nodef/extra-iterable/wiki/cycle
[rotate]: https://github.com/nodef/extra-iterable/wiki/rotate
[reverse]: https://github.com/nodef/extra-iterable/wiki/reverse
[repeat]: https://github.com/nodef/extra-iterable/wiki/repeat
