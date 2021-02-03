Check if iterable contains an infix.

> Alternatives: [hasValue], [hasPrefix], [hasInfix], [hasSuffix], [hasSubsequence], [hasPath].<br>
> Similar: [hasInfix], [searchInfix].

<br>

```javascript
function hasInfix(x, y, fc, fm)
// x:  an iterable
// y:  search infix
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
xiterable.hasInfix(x, [2, 3]);
// → true

xiterable.hasInfix(x, [-2, -3]);
// → false

xiterable.hasInfix(x, [-2, -3], (a, b) => Math.abs(a) - Math.abs(b));
// → true

xiterable.hasInfix(x, [-2, -3], null, v => Math.abs(v));
// → true
```

<br>
<br>


## References

- [Data.List.isInfixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)


[searchInfix]: https://github.com/nodef/extra-iterable/wiki/searchInfix
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[hasPrefix]: https://github.com/nodef/extra-iterable/wiki/hasPrefix
[hasSuffix]: https://github.com/nodef/extra-iterable/wiki/hasSuffix
[hasSubsequence]: https://github.com/nodef/extra-iterable/wiki/hasSubsequence
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
