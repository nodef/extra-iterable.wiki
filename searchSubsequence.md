Finds first index of a subsequence. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
iterable.searchSubsequence(x, y, [fc], [fm]);
// x:  an iterable
// y:  search subsequence
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> start index of subsequence, -1 if not found
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
iterable.searchSubsequence(x, [2, 4]);
// 1

iterable.searchSubsequence(x, [-2, -4]);
// -1

iterable.searchSubsequence(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b));
// 1

iterable.searchSubsequence(x, [-2, -4], null, v => Math.abs(v));
// 1
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[:running:]: https://npm.runkit.com/@extra-iterable/search-subsequence
[:package:]: https://www.npmjs.com/package/@extra-iterable/search-subsequence
[:moon:]: https://www.npmjs.com/package/@extra-iterable/search-subsequence.min
[:ledger:]: https://unpkg.com/@extra-iterable/search-subsequence/
[search]: https://github.com/nodef/extra-iterable/wiki/search
[scan]: https://github.com/nodef/extra-iterable/wiki/scan
[find]: https://github.com/nodef/extra-iterable/wiki/find
[:vhs:]: https://asciinema.org/a/339819
