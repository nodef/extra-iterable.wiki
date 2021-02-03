Finds smallest and largest entries. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [min], [max], [range].

<br>

```javascript
iterable.range(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> [smallest, largest]
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, -3, -4];
iterable.range(x);
// [ [ 3, -4 ], [ 1, 2 ] ]

iterable.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ [ 0, 1 ], [ 3, -4 ] ]

iterable.range(x, null, v => Math.abs(v));
// [ [ 0, 1 ], [ 3, -4 ] ]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[:running:]: https://npm.runkit.com/@extra-iterable/range
[:package:]: https://www.npmjs.com/package/@extra-iterable/range
[:moon:]: https://www.npmjs.com/package/@extra-iterable/range.min
[:ledger:]: https://unpkg.com/@extra-iterable/range/
[min]: https://github.com/nodef/extra-iterable/wiki/min
[max]: https://github.com/nodef/extra-iterable/wiki/max
[range]: https://github.com/nodef/extra-iterable/wiki/range
[:vhs:]: https://asciinema.org/a/339800
