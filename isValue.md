Checks if iterable has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.isValue(x, v, [fc], [fm]);
// x:  an iterable
// v:  value?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3];
iterable.isValue(x, 3);
// false

iterable.isValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// true

iterable.isValue(x, 3, null, v => Math.abs(v));
// true
```

[compare]: https://github.com/nodef/extra-iterable/wiki/isValue
[map]: https://github.com/nodef/extra-iterable/wiki/isValueOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-value
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-value
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-value.min
[:vhs:]: https://asciinema.org/a/328751
[:ledger:]: https://unpkg.com/@extra-iterable/is-value/
