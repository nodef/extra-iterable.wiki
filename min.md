Finds smallest entry. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [min], [max], [range].

<br>

```javascript
iterable.min(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> [index, value]
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, -3, -4];
iterable.min(x);
// [ 3, -4 ]

iterable.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 0, 1 ]

iterable.min(x, null, v => Math.abs(v));
// [ 0, 1 ]
```

<br>
<br>


## References

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[:running:]: https://npm.runkit.com/@extra-iterable/min
[:package:]: https://www.npmjs.com/package/@extra-iterable/min
[:moon:]: https://www.npmjs.com/package/@extra-iterable/min.min
[:ledger:]: https://unpkg.com/@extra-iterable/min/
[max]: https://github.com/nodef/extra-iterable/wiki/max
[min]: https://github.com/nodef/extra-iterable/wiki/min
[range]: https://github.com/nodef/extra-iterable/wiki/range
[:vhs:]: https://asciinema.org/a/339795
