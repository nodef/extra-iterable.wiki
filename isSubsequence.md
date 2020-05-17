Checks if iterable has a subsequence. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.isSubsequence(x, y, [fc], [fm]);
// x:  an iterable
// y:  subsequence?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isSubsequence(x, [2, 4]);
// true

iterable.isSubsequence(x, [-2, -4]);
// false

iterable.isSubsequence(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b));
// true

iterable.isSubsequence(x, [-2, -4], null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[compare]: https://github.com/nodef/extra-iterable/wiki/isSubsequence
[map]: https://github.com/nodef/extra-iterable/wiki/isSubsequenceOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-subsequence
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-subsequence
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-subsequence.min
[:vhs:]: https://asciinema.org/a/328745
[:ledger:]: https://unpkg.com/@extra-iterable/is-subsequence/
