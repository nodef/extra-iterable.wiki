Find indices of an infix.

> Alternatives: [searchInfix], [searchInfixRight], [searchInfixAll].<br>
> Similar: [hasInfix], [searchInfix].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
function searchInfixAll(x, y, fc, fm)
// x:  an iterable
// y:  search infix
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, -2, -3];
var y = [2, 3];
[...xiterable.searchInfixAll(x, y)];
// → [1]

var y = [-2, -3];
[...xiterable.searchInfixAll(x, y)];
// → [4]

[...xiterable.searchInfixAll(x, y, (a, b) => Math.abs(a) - Math.abs(b))];
// → [1, 4]

[...xiterable.searchInfixAll(x, y, null, v => Math.abs(v))];
// → [1, 4]
```

<br>
<br>


## References

- [Data.List.isInfixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)


[searchInfix]: https://github.com/nodef/extra-iterable/wiki/searchInfix
[searchInfixRight]: https://github.com/nodef/extra-iterable/wiki/searchInfixRight
[searchInfixAll]: https://github.com/nodef/extra-iterable/wiki/searchInfixAll
[search]: https://github.com/nodef/extra-iterable/wiki/search
[find]: https://github.com/nodef/extra-iterable/wiki/find
[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
