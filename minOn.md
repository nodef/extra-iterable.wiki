Finds smallest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.minOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.minOn(x);
// -4

iterable.minOn(x, v => Math.abs(v));
// 1
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[compare]: https://github.com/nodef/extra-iterable/wiki/min
[map]: https://github.com/nodef/extra-iterable/wiki/minOn
[:running:]: https://npm.runkit.com/@extra-iterable/min-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/min-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/min-on.min
[:vhs:]: https://asciinema.org/a/328766
[:ledger:]: https://unpkg.com/@extra-iterable/min-on/
