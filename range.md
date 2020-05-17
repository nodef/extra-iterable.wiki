Finds smallest and largest values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [max], [maxIndex].<br>
> Similar: [min], [max], [range].

```javascript
iterable.range(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> [min, max]
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.range(x);
// [ -4, 2 ]

iterable.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 1, -4 ]

iterable.range(x, null, v => Math.abs(v));
// [ 1, -4 ]
```

### references

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[:running:]: https://npm.runkit.com/@extra-iterable/range
[:package:]: https://www.npmjs.com/package/@extra-iterable/range
[:moon:]: https://www.npmjs.com/package/@extra-iterable/range.min
[:ledger:]: https://unpkg.com/@extra-iterable/range/
[:vhs:]: https://asciinema.org/a/331204
[max]: https://github.com/nodef/extra-iterable/wiki/max
[maxIndex]: https://github.com/nodef/extra-iterable/wiki/maxIndex
[min]: https://github.com/nodef/extra-iterable/wiki/min
[range]: https://github.com/nodef/extra-iterable/wiki/range
