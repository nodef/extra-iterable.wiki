Repeats an iterable given times. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [repeat], [cycle], [rotate], [reverse].

<br>

```javascript
iterable.repeat(x, [n]);
// x: an iterable
// n: times (-1 => Inf)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2];
[...iterable.repeat(x, 2)];
// [ 1, 2, 1, 2 ]

[...iterable.repeat(x, 3)];
// [ 1, 2, 1, 2, 1, 2 ]
```

<br>
<br>


## References

- [String.prototype.repeat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/repeat)
- [Collections.nCopies: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#nCopies(int,%20T))

[:running:]: https://npm.runkit.com/@extra-iterable/repeat
[:package:]: https://www.npmjs.com/package/@extra-iterable/repeat
[:moon:]: https://www.npmjs.com/package/@extra-iterable/repeat.min
[:ledger:]: https://unpkg.com/@extra-iterable/repeat/
[repeat]: https://github.com/nodef/extra-iterable/wiki/repeat
[cycle]: https://github.com/nodef/extra-iterable/wiki/cycle
[rotate]: https://github.com/nodef/extra-iterable/wiki/rotate
[reverse]: https://github.com/nodef/extra-iterable/wiki/reverse
[:vhs:]: https://asciinema.org/a/339805
