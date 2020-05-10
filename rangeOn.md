Finds smallest and largest values. [:running:] [:vhs:] [:package:] [:moon:]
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
[:vhs:]: https://asciinema.org/a/dQt19M2cu3pjvjaNzroesEA8R
[:package:]: https://www.npmjs.com/package/@extra-iterable/range-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/range-on.min
