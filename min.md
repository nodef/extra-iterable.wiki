Finds smallest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.min(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.min(x);
// -4

iterable.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// 1
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[compare]: https://github.com/nodef/extra-iterable/wiki/min
[map]: https://github.com/nodef/extra-iterable/wiki/minOn
[:running:]: https://npm.runkit.com/@extra-iterable/min
[:package:]: https://www.npmjs.com/package/@extra-iterable/min
[:moon:]: https://www.npmjs.com/package/@extra-iterable/min.min
[:vhs:]: https://asciinema.org/a/328765
[:ledger:]: https://unpkg.com/@extra-iterable/min/
