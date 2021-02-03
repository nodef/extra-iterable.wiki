Merges values from iterables. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
iterable.interleave(xs);
// xs: iterables
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
var y = [10, 20, 30, 40];
[...iterable.interleave([x, y])];
// [ 1, 10, 2, 20, 3, 30, 4, 40 ]

var y = [10, 20];
[...iterable.interleave([x, y])];
// [ 1, 10, 2, 20, 3, 4 ]
```

<br>
<br>


## References

- [Data.List.intersperse: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intersperse)
- [Data.List.intercalate: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intercalate)
- [itertools.interleave: Rust](https://docs.rs/itertools/0.6.0/itertools/structs/struct.Interleave.html)

[interleave]: https://github.com/nodef/extra-iterable/wiki/interleave
[intersperse]: https://github.com/nodef/extra-iterable/wiki/intersperse
[:running:]: https://npm.runkit.com/@extra-iterable/interleave
[:package:]: https://www.npmjs.com/package/@extra-iterable/interleave
[:moon:]: https://www.npmjs.com/package/@extra-iterable/interleave.min
[:ledger:]: https://unpkg.com/@extra-iterable/interleave/
[intermix]: https://github.com/nodef/extra-iterable/wiki/intermix
[interpolate]: https://github.com/nodef/extra-iterable/wiki/interpolate
[:vhs:]: https://asciinema.org/a/339763
