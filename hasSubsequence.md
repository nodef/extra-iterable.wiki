Check if iterable has a subsequence.

> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].<br>
> Similar: [hasSubsequence], [searchSubsequence].

<br>

```javascript
function hasSubsequence(x, y, fc, fm)
// x:  an iterable
// y:  search subsequence
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
xiterable.hasSubsequence(x, [2, 4]);
// → true

xiterable.hasSubsequence(x, [-2, -4]);
// → false

xiterable.hasSubsequence(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b));
// → true

xiterable.hasSubsequence(x, [-2, -4], null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isSubsequenceOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSubsequenceOf)
- [List-Extra.isSubsequenceOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSubsequenceOf)


[searchSubsequence]: https://github.com/nodef/extra-iterable/wiki/searchSubsequence
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
