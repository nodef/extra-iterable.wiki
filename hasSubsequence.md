Checks if iterable has a subsequence. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [isSubsequence], [searchSubsequence].<br>
> Similar: [isValue], [isPrefix], [isInfix], [isSuffix], [isSubsequence].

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

[:running:]: https://npm.runkit.com/@extra-iterable/is-subsequence
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-subsequence
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-subsequence.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-subsequence/
[isPrefix]: https://github.com/nodef/extra-iterable/wiki/isPrefix
[isInfix]: https://github.com/nodef/extra-iterable/wiki/isInfix
[isSuffix]: https://github.com/nodef/extra-iterable/wiki/isSuffix
[isSubsequence]: https://github.com/nodef/extra-iterable/wiki/isSubsequence
[isValue]: https://github.com/nodef/extra-iterable/wiki/isValue
[:vhs:]: https://asciinema.org/a/339778
[searchSubsequence]: https://github.com/nodef/extra-iterable/wiki/searchSubsequence
