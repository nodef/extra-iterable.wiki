Removes duplicate values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.uniqueOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 2, 3];
[...iterable.uniqueOn(x)];
// [ 1, 2, 3, 4 ]

var x = [1, 2, 3, 4, -2, -3];
[...iterable.uniqueOn(x, v => Math.abs(v))];
// [ 1, 2, 3, 4 ]
```

### references

- [Data.List.nub: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:nub)
- [List-Extra.unique: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#unique)
- [List-Extra.uniqueBy: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#uniqueBy)
- [_.uniq: lodash](https://lodash.com/docs/4.17.15#uniq)

[compare]: https://github.com/nodef/extra-iterable/wiki/unique
[map]: https://github.com/nodef/extra-iterable/wiki/uniqueOn
[:running:]: https://npm.runkit.com/@extra-iterable/unique-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/unique-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/unique-on.min
[:vhs:]: https://asciinema.org/a/328792
[:ledger:]: https://unpkg.com/@extra-iterable/unique-on/
