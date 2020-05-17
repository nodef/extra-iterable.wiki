Gives values present in both iterables. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.intersection(x, y, [fc], [fm]);
// x:  an iterable
// y:  another iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```
> :stopwatch: Compare function => O(n²).

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
[...iterable.intersection(x, [2, 3, 5])];
// [ 2, 3 ]

[...iterable.intersection(x, [-2, -3, -5], (a, b) => Math.abs(a) - Math.abs(b))];
// [ 2, 3 ]

[...iterable.intersection(x, [-2, -3, -5], null, v => Math.abs(v))];
// [ 2, 3 ]
```

### references

- [Data.Set.intersection: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection: Python](https://www.programiz.com/python-programming/methods/set/intersection)

[compare]: https://github.com/nodef/extra-iterable/wiki/intersection
[map]: https://github.com/nodef/extra-iterable/wiki/intersectionOn
[:running:]: https://npm.runkit.com/@extra-iterable/intersection
[:package:]: https://www.npmjs.com/package/@extra-iterable/intersection
[:moon:]: https://www.npmjs.com/package/@extra-iterable/intersection.min
[:ledger:]: https://unpkg.com/@extra-iterable/intersection/
[:vhs:]: https://asciinema.org/a/331169
