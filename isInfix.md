Checks if iterable contains an infix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.isInfix(x, y, [fn]);
// x:  an iterable
// y:  infix?
// fn: compare function (a, b)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isInfix(x, [2, 3]);
// true

iterable.isInfix(x, [-2, -3]);
// false

iterable.isInfix(x, [-2, -3], (a, b) => Math.abs(a) - Math.abs(b));
// true
```

### references

- [Data.List.isInfixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)

[compare]: https://github.com/nodef/extra-iterable/wiki/isInfix
[map]: https://github.com/nodef/extra-iterable/wiki/isInfixOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-infix
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-infix
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-infix.min
[:vhs:]: https://asciinema.org/a/328736
[:ledger:]: https://unpkg.com/@extra-iterable/is-infix/
