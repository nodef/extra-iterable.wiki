Copies part of iterable to another. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [copy], [copyWithin].<br>
> Similar: [copy], [fill].

<br>

```javascript
iterable.copy(x, y, [j], [i], [I]);
// x: target iterable
// y: source iterable
// j: write index (0)
// i: read start index (0)
// I: read end index (X)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
var y = [10, 20, 30];
[...iterable.copy(x, y)];
// [ 10, 20, 30, 4, 5 ]

[...iterable.copy(x, y, 1)];
// [ 1, 10, 20, 30, 5 ]

[...iterable.copy(x, y, 1, 1)];
// [ 1, 20, 30, 4, 5 ]

[...iterable.copy(x, y, 1, 1, 2)];
// [ 1, 20, 3, 4, 5 ]
```

<br>
<br>


## References

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [Collections.copy: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#copy(java.util.List,%20java.util.List))

[:running:]: https://npm.runkit.com/@extra-iterable/copy
[:package:]: https://www.npmjs.com/package/@extra-iterable/copy
[:moon:]: https://www.npmjs.com/package/@extra-iterable/copy.min
[:ledger:]: https://unpkg.com/@extra-iterable/copy/
[copy]: https://github.com/nodef/extra-iterable/wiki/copy
[copyWithin]: https://github.com/nodef/extra-iterable/wiki/copyWithin
[fill]: https://github.com/nodef/extra-iterable/wiki/fill
[:vhs:]: https://asciinema.org/a/339726
