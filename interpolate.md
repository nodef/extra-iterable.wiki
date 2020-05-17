Estimates new values between existing ones. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

```javascript
iterable.interpolate(x, fn);
// x:  an iterable
// fn: combine function (a, b)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
[...iterable.interpolate(x, (a, b) => (a + b)/2)];
// [ 1, 1.5, 2, 2.5, 3 ]
```

[:running:]: https://npm.runkit.com/@extra-iterable/interpolate
[:vhs:]: https://asciinema.org/a/331096
[:package:]: https://www.npmjs.com/package/@extra-iterable/interpolate
[:moon:]: https://www.npmjs.com/package/@extra-iterable/interpolate.min
[:ledger:]: https://unpkg.com/@extra-iterable/interpolate/
