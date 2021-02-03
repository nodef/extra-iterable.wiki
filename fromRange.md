Generates iterable from given number range. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [from], [fromRange], [fromCall], [fromApply].

<br>

```javascript
iterable.fromRange([v], [V], [s]);
// v: start number (0)
// V: stop number, excluding (end)
// s: step size (1)
```

```javascript
const iterable = require("extra-iterable");

[...iterable.fromRange(0, 4)];
// [ 0, 1, 2, 3 ]

[...iterable.fromRange(0, 8, 2)];
// [ 0, 2, 4, 6 ]
```

[:running:]: https://npm.runkit.com/@extra-iterable/from-range
[:package:]: https://www.npmjs.com/package/@extra-iterable/from-range
[:moon:]: https://www.npmjs.com/package/@extra-iterable/from-range.min
[:ledger:]: https://unpkg.com/@extra-iterable/from-range/
[from]: https://github.com/nodef/extra-iterable/wiki/from
[fromRange]: https://github.com/nodef/extra-iterable/wiki/fromRange
[fromApply]: https://github.com/nodef/extra-iterable/wiki/fromApply
[:vhs:]: https://asciinema.org/a/339753
