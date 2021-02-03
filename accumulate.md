Produces accumulating values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
iterable.accumulate(x, fr, [acc]);
// x:   an iterable
// fr:  reduce function (acc, v, i, x)
// acc: initial value
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
[...iterable.accumulate(x, (acc, v) => acc+v)];
// [ 1, 3, 6, 10 ]

[...iterable.accumulate(x, (acc, v) => acc+v, 100)];
// [ 101, 103, 106, 110 ]
```

<br>
<br>


## References

- [Data.List.scanl: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:scanl)
- [itertools.accumulate: Python](https://docs.python.org/3/library/itertools.html#itertools.accumulate)

[:running:]: https://npm.runkit.com/@extra-iterable/accumulate
[:package:]: https://www.npmjs.com/package/@extra-iterable/accumulate
[:moon:]: https://www.npmjs.com/package/@extra-iterable/accumulate.min
[:ledger:]: https://unpkg.com/@extra-iterable/accumulate/
[map]: https://github.com/nodef/extra-iterable/wiki/map
[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[:vhs:]: https://asciinema.org/a/339721
