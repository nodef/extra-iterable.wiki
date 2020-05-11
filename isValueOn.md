Checks if iterable has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.isValueOn(x, v, [fn], [ths]);
// x:   an iterable
// v:   value?
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3];
iterable.isValueOn(x, 3);
// false

iterable.isValueOn(x, 3, v => Math.abs(v));
// true
```

[compare]: https://github.com/nodef/extra-iterable/wiki/isValue
[map]: https://github.com/nodef/extra-iterable/wiki/isValueOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-value-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-value-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-value-on.min
[:vhs:]: https://asciinema.org/a/328752
[:ledger:]: https://unpkg.com/@extra-iterable/is-value-on/
