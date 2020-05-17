Finds index of smallest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.minIndex(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.minIndex(x);
// 3                ^

iterable.minIndex(x, (a, b) => Math.abs(a) - Math.abs(b));
// 0     ^
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[compare]: https://github.com/nodef/extra-iterable/wiki/minIndex
[map]: https://github.com/nodef/extra-iterable/wiki/minIndexOn
[:running:]: https://npm.runkit.com/@extra-iterable/min-index
[:vhs:]: https://asciinema.org/a/329743
[:package:]: https://www.npmjs.com/package/@extra-iterable/min-index
[:moon:]: https://www.npmjs.com/package/@extra-iterable/min-index.min
[:ledger:]: https://unpkg.com/@extra-iterable/min-index/
