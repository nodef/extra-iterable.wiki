Gives values present in both iterables. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.intersectionOn(x, y, [fn], [ths]);
// x:   an iterable
// y:   another iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
[...iterable.intersectionOn(x, [2, 3, 5])];
// [ 2, 3 ]

[...iterable.intersectionOn(x, [-2, -3, -5], v => Math.abs(v))];
// [ 2, 3 ]
```

### references

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)

[compare]: https://github.com/nodef/extra-iterable/wiki/intersection
[map]: https://github.com/nodef/extra-iterable/wiki/intersectionOn
[:running:]: https://npm.runkit.com/@extra-iterable/intersection-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/intersection-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/intersection-on.min
[:vhs:]: https://asciinema.org/a/328731
[:ledger:]: https://unpkg.com/@extra-iterable/intersection-on/
