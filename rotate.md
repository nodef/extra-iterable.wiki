Rotate values in iterable.

> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
function rotate(x, n)
// x: an iterable
// n: rotate amount (+ve: left, -ve: right) [0]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
[...xiterable.rotate(x, 1)];
// → [2, 3, 4, 1]

[...xiterable.rotate(x, 2)];
// → [3, 4, 1, 2]

[...xiterable.rotate(x, -1)];
// → [4, 1, 2, 3]
```

<br>
<br>


## References

- [Collections.rotate: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#xiterable.rotate(java.util.List,%20int))
- [arr-rotate: @kevva](https://www.npmjs.com/package/arr-rotate)


[cycle]: https://github.com/nodef/extra-iterable/wiki/cycle
[rotate]: https://github.com/nodef/extra-iterable/wiki/rotate
[reverse]: https://github.com/nodef/extra-iterable/wiki/reverse
[repeat]: https://github.com/nodef/extra-iterable/wiki/repeat
