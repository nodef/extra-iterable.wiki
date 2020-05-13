Combines values from iterables, till first. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [zip], [zipShortest], [zipLongest], [zipFirst].

```javascript
iterable.zipFirst(xs, [vd], [fn], [ths]);
// xs:  iterables
// vd:  default value
// fn:  map function (vs, i, xs)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
var y = [4, 5];
[...iterable.zipFirst([x, y], 0)];
// [ [ 1, 4 ], [ 2, 5 ], [ 3, 0 ] ]

[...iterable.zipFirst([x, y], 0, ([a, b]) => a + b)];
// [ 5, 7, 3 ]
```

### references

- [Data.List.zipWith: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [zip: Python](https://www.programiz.com/python-programming/methods/built-in/zip)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)

[zip]: https://github.com/nodef/extra-iterable/wiki/zip
[zipShortest]: https://github.com/nodef/extra-iterable/wiki/zipShortest
[zipLongest]: https://github.com/nodef/extra-iterable/wiki/zipLongest
[zipFirst]: https://github.com/nodef/extra-iterable/wiki/zipFirst
[:running:]: https://npm.runkit.com/@extra-iterable/zip-first
[:vhs:]: https://asciinema.org/a/329805
[:package:]: https://www.npmjs.com/package/@extra-iterable/zip-first
[:moon:]: https://www.npmjs.com/package/@extra-iterable/zip-first.min
[:ledger:]: https://unpkg.com/@extra-iterable/zip-first/
