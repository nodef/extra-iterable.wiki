Finds largest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [max], [maxIndex].<br>
> Similar: [min], [max], [range].

```javascript
iterable.max(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.max(x);
// 2

iterable.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// -4

iterable.max(x, null, v => Math.abs(v));
// -4
```

### references

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)

[:running:]: https://npm.runkit.com/@extra-iterable/max
[:package:]: https://www.npmjs.com/package/@extra-iterable/max
[:moon:]: https://www.npmjs.com/package/@extra-iterable/max.min
[:ledger:]: https://unpkg.com/@extra-iterable/max/
[:vhs:]: https://asciinema.org/a/331194
[max]: https://github.com/nodef/extra-iterable/wiki/max
[maxIndex]: https://github.com/nodef/extra-iterable/wiki/maxIndex
[min]: https://github.com/nodef/extra-iterable/wiki/min
[range]: https://github.com/nodef/extra-iterable/wiki/range
