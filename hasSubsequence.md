Checks if iterable has a subsequence. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [hasSubsequence], [searchSubsequence].<br>
> Similar: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence].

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
iterable.hasSubsequence(x, [2, 4]);
// true

iterable.hasSubsequence(x, [-2, -4]);
// false

iterable.hasSubsequence(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b));
// true

iterable.hasSubsequence(x, [-2, -4], null, v => Math.abs(v));
// true
```

### references

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[:running:]: https://npm.runkit.com/@extra-iterable/is-subsequence
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-subsequence
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-subsequence.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-subsequence/
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[:vhs:]: https://asciinema.org/a/339778
[searchSubsequence]: https://github.com/nodef/extra-iterable/wiki/searchSubsequence
