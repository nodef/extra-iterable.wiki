Finds smallest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [min], [minIndex].<br>
> Similar: [min], [max], [range].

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

iterable.min(x, null, v => Math.abs(v));
// 1
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[:running:]: https://npm.runkit.com/@extra-iterable/min
[:package:]: https://www.npmjs.com/package/@extra-iterable/min
[:moon:]: https://www.npmjs.com/package/@extra-iterable/min.min
[:ledger:]: https://unpkg.com/@extra-iterable/min/
[:vhs:]: https://asciinema.org/a/331198
[max]: https://github.com/nodef/extra-iterable/wiki/max
[maxIndex]: https://github.com/nodef/extra-iterable/wiki/maxIndex
[min]: https://github.com/nodef/extra-iterable/wiki/min
[range]: https://github.com/nodef/extra-iterable/wiki/range
[minIndex]: https://github.com/nodef/extra-iterable/wiki/minIndex
