Finds largest entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [min], [max], [range].

<br>

```javascript
iterable.max(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> [index, value]
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, -3, -4];
iterable.max(x);
// [ 1, 2 ]

iterable.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 3, -4 ]

iterable.max(x, null, v => Math.abs(v));
// [ 3, -4 ]
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)

[:running:]: https://npm.runkit.com/@extra-iterable/max
[:package:]: https://www.npmjs.com/package/@extra-iterable/max
[:moon:]: https://www.npmjs.com/package/@extra-iterable/max.min
[:ledger:]: https://unpkg.com/@extra-iterable/max/
[max]: https://github.com/nodef/extra-iterable/wiki/max
[min]: https://github.com/nodef/extra-iterable/wiki/min
[range]: https://github.com/nodef/extra-iterable/wiki/range
[:vhs:]: https://asciinema.org/a/339792
