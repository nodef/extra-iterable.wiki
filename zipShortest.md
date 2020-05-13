Combines values from iterables, till shortest. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [zip], [zipShortest], [zipLongest], [zipFirst].

```javascript
iterable.zipShortest(xs, [vd], [fn], [ths]);
// xs:  iterables
// vd:  default value
// fn:  map function (vs, i, xs)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
var y = [4, 5];
[...iterable.zipShortest([x, y])];
// [ [ 1, 4 ], [ 2, 5 ] ]

[...iterable.zipShortest([x, y], 0, ([a, b]) => a + b)];
// [ 5, 7 ]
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
[:running:]: https://npm.runkit.com/@extra-iterable/zip-shortest
[:vhs:]: https://asciinema.org/a/329807
[:package:]: https://www.npmjs.com/package/@extra-iterable/zip-shortest
[:moon:]: https://www.npmjs.com/package/@extra-iterable/zip-shortest.min
[:ledger:]: https://unpkg.com/@extra-iterable/zip-shortest/
