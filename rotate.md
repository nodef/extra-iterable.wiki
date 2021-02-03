Rotates values in iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
iterable.rotate(x, [n]);
// x: an iterable
// n: rotate amount (+ve: left, -ve: right) (0)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
[...iterable.rotate(x, 1)];
// [ 2, 3, 4, 1 ]

[...iterable.rotate(x, 2)];
// [ 3, 4, 1, 2 ]

[...iterable.rotate(x, -1)];
// [ 4, 1, 2, 3 ]
```

<br>
<br>


## References

- [Collections.rotate: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#rotate(java.util.List,%20int))
- [arr-rotate: @kevva](https://www.npmjs.com/package/arr-rotate)

[:running:]: https://npm.runkit.com/@extra-iterable/rotate
[:package:]: https://www.npmjs.com/package/@extra-iterable/rotate
[:moon:]: https://www.npmjs.com/package/@extra-iterable/rotate.min
[:ledger:]: https://unpkg.com/@extra-iterable/rotate/
[repeat]: https://github.com/nodef/extra-iterable/wiki/repeat
[cycle]: https://github.com/nodef/extra-iterable/wiki/cycle
[rotate]: https://github.com/nodef/extra-iterable/wiki/rotate
[reverse]: https://github.com/nodef/extra-iterable/wiki/reverse
[:vhs:]: https://asciinema.org/a/339808
