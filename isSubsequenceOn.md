Checks if iterable has a subsequence. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.isSubsequenceOn(x, y, [fn], [ths]);
// x:   an iterable
// y:   subsequence?
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isSubsequenceOn(x, [2, 4]);
// true

iterable.isSubsequenceOn(x, [-2, -4]);
// false

iterable.isSubsequenceOn(x, [-2, -4], v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[compare]: https://github.com/nodef/extra-iterable/wiki/isSubsequence
[map]: https://github.com/nodef/extra-iterable/wiki/isSubsequenceOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-subsequence-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-subsequence-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-subsequence-on.min
[:vhs:]: https://asciinema.org/a/328746
[:ledger:]: https://unpkg.com/@extra-iterable/is-subsequence-on/
