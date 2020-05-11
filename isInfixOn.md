Checks if iterable contains an infix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.isInfixOn(x, y, [fn], [ths]);
// x:   an iterable
// y:   infix?
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isInfixOn(x, [2, 3]);
// true

iterable.isInfixOn(x, [-2, -3]);
// false

iterable.isInfixOn(x, [-2, -3], v => Math.abs(v));
// true
```

### references

- [Data.List.isInfixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)

[compare]: https://github.com/nodef/extra-iterable/wiki/isInfix
[map]: https://github.com/nodef/extra-iterable/wiki/isInfixOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-infix-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-infix-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-infix-on.min
[:vhs:]: https://asciinema.org/a/328737
[:ledger:]: https://unpkg.com/@extra-iterable/is-infix-on/
