Generates iterable from given number range. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [fromRange], [fromApply].

```javascript
iterable.fromRange(v, [s], [V]);
// v: start number
// s: step size
// V: end number (excluding)
```

```javascript
const iterable = require('extra-iterable');

[...iterable.fromRange(0, 1, 4)];
// [ 0, 1, 2, 3 ]

[...iterable.fromRange(0, 2, 8)];
// [ 0, 2, 4, 6 ]
```

[:running:]: https://npm.runkit.com/@extra-iterable/from-range
[:package:]: https://www.npmjs.com/package/@extra-iterable/from-range
[:moon:]: https://www.npmjs.com/package/@extra-iterable/from-range.min
[:ledger:]: https://unpkg.com/@extra-iterable/from-range/
[:vhs:]: https://asciinema.org/a/331156
[from]: https://github.com/nodef/extra-iterable/wiki/from
[fromRange]: https://github.com/nodef/extra-iterable/wiki/fromRange
[fromApply]: https://github.com/nodef/extra-iterable/wiki/fromApply
