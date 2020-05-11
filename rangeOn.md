Finds smallest and largest values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.rangeOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
// --> [min, max]
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.rangeOn(x);
// [ -4, 2 ]

iterable.rangeOn(x, v => Math.abs(v));
// [ 1, -4 ]
```

### references

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)

[compare]: https://github.com/nodef/extra-iterable/wiki/range
[map]: https://github.com/nodef/extra-iterable/wiki/rangeOn
[:running:]: https://npm.runkit.com/@extra-iterable/range-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/range-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/range-on.min
[:vhs:]: https://asciinema.org/a/328772
[:ledger:]: https://unpkg.com/@extra-iterable/range-on/
