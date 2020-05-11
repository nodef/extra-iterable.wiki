Checks if there are no duplicate values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.isUniqueOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -1, -2];
iterable.isUniqueOn(x);
// true

iterable.isUniqueOn(x, v => Math.abs(v));
// false
```

### references

- [Data.List.Unique.isUnique: Haskell](https://hackage.haskell.org/package/Unique-0.4.7.7/docs/Data-List-Unique.html#v:isUnique)
- [List-Extra.allDifferent: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferent)
- [List-Extra.allDifferentBy: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferentBy)
- [is-iterable-uniq: @Richienb](https://www.npmjs.com/package/is-iterable-uniq)

[compare]: https://github.com/nodef/extra-iterable/wiki/isUnique
[map]: https://github.com/nodef/extra-iterable/wiki/isUniqueOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-unique-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-unique-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-unique-on.min
[:vhs:]: https://asciinema.org/a/328750
[:ledger:]: https://unpkg.com/@extra-iterable/is-unique-on/
