Finds largest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.maxOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.maxOn(x);
// 2

iterable.maxOn(x, v => Math.abs(v));
// -4
```

### references

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)

[compare]: https://github.com/nodef/extra-iterable/wiki/max
[map]: https://github.com/nodef/extra-iterable/wiki/maxOn
[:running:]: https://npm.runkit.com/@extra-iterable/max-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/max-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/max-on.min
[:vhs:]: https://asciinema.org/a/328762
[:ledger:]: https://unpkg.com/@extra-iterable/max-on/
