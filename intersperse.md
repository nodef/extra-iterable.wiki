Places a separator between every value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
iterable.intersperse(x, v);
// x: an iterable
// v: separator
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3];
[...iterable.intersperse(x, 10)];
// [ 1, 10, 2, 10, 3 ]

var x = [1, 2, 3, 4];
[...iterable.intersperse(x, 10)];
// [ 1, 10, 2, 10, 3, 10, 4 ]
```

<br>
<br>


## References

- [Data.List.intersperse: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intersperse)
- [Data.List.intercalate: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intercalate)

[interleave]: https://github.com/nodef/extra-iterable/wiki/interleave
[intersperse]: https://github.com/nodef/extra-iterable/wiki/intersperse
[:running:]: https://npm.runkit.com/@extra-iterable/intersperse
[:package:]: https://www.npmjs.com/package/@extra-iterable/intersperse
[:moon:]: https://www.npmjs.com/package/@extra-iterable/intersperse.min
[:ledger:]: https://unpkg.com/@extra-iterable/intersperse/
[intermix]: https://github.com/nodef/extra-iterable/wiki/intermix
[interpolate]: https://github.com/nodef/extra-iterable/wiki/interpolate
[:vhs:]: https://asciinema.org/a/339767
