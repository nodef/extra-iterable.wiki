Keeps similar values together and in order. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.group(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 2, -2, -2, 4];
[...iterable.group(x)];
// [ [ 1 ], [ 2, 2 ], [ -2, -2 ], [ 4 ] ]

[...iterable.group(x, (a, b) => Math.abs(a) - Math.abs(b))];
// [ [ 1 ], [ 2, 2, -2, -2 ], [ 4 ] ]

[...iterable.group(x, null, v => Math.abs(v))];
// [ [ 1 ], [ 2, 2, -2, -2 ], [ 4 ] ]
```

### references

- [Data.List.groupBy: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:groupBy)
- [List-Extra.group: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#group)
- [List-Extra.groupWhile: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupWhile)

[compare]: https://github.com/nodef/extra-iterable/wiki/group
[map]: https://github.com/nodef/extra-iterable/wiki/groupOn
[:running:]: https://npm.runkit.com/@extra-iterable/group
[:package:]: https://www.npmjs.com/package/@extra-iterable/group
[:moon:]: https://www.npmjs.com/package/@extra-iterable/group.min
[:vhs:]: https://asciinema.org/a/328723
[:ledger:]: https://unpkg.com/@extra-iterable/group/
