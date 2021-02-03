Find first index of a subsequence.

> Similar: [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function searchSubsequence(x, y, fc, fm)
// x:  an iterable
// y:  search subsequence
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
xiterable.searchSubsequence(x, [2, 4]);
// → 1

xiterable.searchSubsequence(x, [-2, -4]);
// → -1

xiterable.searchSubsequence(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b));
// → 1

xiterable.searchSubsequence(x, [-2, -4], null, v => Math.abs(v));
// → 1
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)


[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[search]: https://github.com/nodef/extra-iterable/wiki/search
[find]: https://github.com/nodef/extra-iterable/wiki/find
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
