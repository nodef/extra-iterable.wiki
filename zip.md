Combines values from iterables. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [cartesianProduct], [zip].

<br>

```javascript
iterable.zip(xs, [fm], [ft], [vd]);
// xs: iterables
// fm: map function (vs, i, xs)
// ft: till function (dones) (some)
// vd: default value
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3];
var y = [4, 5];
[...iterable.zip([x, y])];
// [ [ 1, 4 ], [ 2, 5 ] ] (shortest)

[...iterable.zip([x, y], ([a, b]) => a + b)];
// [ 5, 7 ]

[...iterable.zip([x, y], null, iterable.some)];
// [ [ 1, 4 ], [ 2, 5 ] ] (shortest)

[...iterable.zip([x, y], null, iterable.every, 0)];
// [ [ 1, 4 ], [ 2, 5 ], [ 3, 0 ] ] (longest)

[...iterable.zip([x, y], null, iterable.head, 0)];
// [ [ 1, 4 ], [ 2, 5 ], [ 3, 0 ] ] (first)
```

<br>
<br>


## References

- [Data.List.zipWith: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [zip: Python](https://www.programiz.com/python-programming/methods/built-in/zip)
- [itertools.zip_longest: Python](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)

[:running:]: https://npm.runkit.com/@extra-iterable/zip
[:package:]: https://www.npmjs.com/package/@extra-iterable/zip
[:moon:]: https://www.npmjs.com/package/@extra-iterable/zip.min
[:ledger:]: https://unpkg.com/@extra-iterable/zip/
[cartesianProduct]: https://github.com/nodef/extra-iterable/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-iterable/wiki/zip
[:vhs:]: https://asciinema.org/a/339843
