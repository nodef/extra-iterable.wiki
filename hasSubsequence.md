Checks if iterable has a subsequence. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].<br>
> Similar: [hasSubsequence], [searchSubsequence].

<br>

```javascript
iterable.hasSubsequence(x, y, [fc], [fm]);
// x:  an iterable
// y:  subsequence?
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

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

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)

[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[searchSubsequence]: https://github.com/nodef/extra-iterable/wiki/searchSubsequence
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[:running:]: https://npm.runkit.com/@extra-iterable/has-subsequence
[:vhs:]: https://asciinema.org/a/343826
[:package:]: https://www.npmjs.com/package/@extra-iterable/has-subsequence
[:moon:]: https://www.npmjs.com/package/@extra-iterable/has-subsequence.min
[:ledger:]: https://unpkg.com/@extra-iterable/has-subsequence/
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
