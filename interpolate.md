Estimates new values between existing ones. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
iterable.interpolate(x, fc);
// x:  an iterable
// fc: combine function (a, b)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3];
[...iterable.interpolate(x, (a, b) => (a + b)/2)];
// [ 1, 1.5, 2, 2.5, 3 ]
```

[:running:]: https://npm.runkit.com/@extra-iterable/interpolate
[:package:]: https://www.npmjs.com/package/@extra-iterable/interpolate
[:moon:]: https://www.npmjs.com/package/@extra-iterable/interpolate.min
[:ledger:]: https://unpkg.com/@extra-iterable/interpolate/
[interleave]: https://github.com/nodef/extra-iterable/wiki/interleave
[intermix]: https://github.com/nodef/extra-iterable/wiki/intermix
[intersperse]: https://github.com/nodef/extra-iterable/wiki/intersperse
[interpolate]: https://github.com/nodef/extra-iterable/wiki/interpolate
[:vhs:]: https://asciinema.org/a/339765
