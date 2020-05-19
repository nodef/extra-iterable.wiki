Places values of an iterable between another. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [interleave], [intermix], [interpolate], [intersperse].

```javascript
iterable.intermix(x, y, [s], [t], [m], [n]);
// x: an iterable
// y: another iterable
// s: step size for x (1)
// t: step size for y (1)
// m: number of values from x (s)
// n: number of values from y (t)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
var y = [10, 20, 30];
[...iterable.intermix(x, [10])];
// [ 1, 10, 2, 10, 3, 10, 4 ]

[...iterable.intermix(x, y)];
// [ 1, 10, 2, 20, 3, 30, 4 ]

[...iterable.intermix(x, y, 2)];
// [ 1, 2, 10, 3, 4 ]

[...iterable.intermix(x, y, 1, 2)];
// [ 1, 10, 20, 2, 30, 10, 3, 20, 30, 4 ]
```

### references

- [Data.List.intersperse: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intersperse)
- [Data.List.intercalate: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:intercalate)

[:running:]: https://npm.runkit.com/@extra-iterable/intermix
[:package:]: https://www.npmjs.com/package/@extra-iterable/intermix
[:moon:]: https://www.npmjs.com/package/@extra-iterable/intermix.min
[:ledger:]: https://unpkg.com/@extra-iterable/intermix/
[:vhs:]: https://asciinema.org/a/331167
[interleave]: https://github.com/nodef/extra-iterable/wiki/interleave
[intermix]: https://github.com/nodef/extra-iterable/wiki/intermix
[intersperse]: https://github.com/nodef/extra-iterable/wiki/intersperse
[interpolate]: https://github.com/nodef/extra-iterable/wiki/interpolate
