Combines values from iterables, till longest. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [zip], [zipLongest].

```javascript
iterable.zipLongest(xs, vd, [fn], [ths]);
// xs:  iterables
// vd:  default value
// fn:  map function (vs, i, xs)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
var y = [4, 5];
[...iterable.zipLongest([x, y], 0)];
// [ [ 1, 4 ], [ 2, 5 ], [ 3, 0 ] ]

[...iterable.zipLongest([x, y], 0, ([a, b]) => a + b)];
// [ 5, 7, 3 ]
```

### references

- [Data.List.zipWith: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [itertools.zip_longest: Python](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)

[zip]: https://github.com/nodef/extra-iterable/wiki/zip
[zipLongest]: https://github.com/nodef/extra-iterable/wiki/zipLongest
[:running:]: https://npm.runkit.com/@extra-iterable/zip-longest
[:package:]: https://www.npmjs.com/package/@extra-iterable/zip-longest
[:moon:]: https://www.npmjs.com/package/@extra-iterable/zip-longest.min
[:vhs:]: https://asciinema.org/a/328908
[:ledger:]: https://unpkg.com/@extra-iterable/zip-longest/
