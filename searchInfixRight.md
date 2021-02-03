Finds last index of an infix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [searchInfix], [searchInfixRight], [searchInfixAll].<br>
> Similar: [hasInfix], [searchInfix].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
iterable.searchInfixRight(x, y, fc, [fm]);
// x:  an iterable
// y:  search infix
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
var y = [2, 3];
iterable.searchInfixRight(x, y);
// 1

var y = [-2, -3];
iterable.searchInfixRight(x, y);
// -1

iterable.searchInfixRight(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// 1

iterable.searchInfixRight(x, y, null, v => Math.abs(v));
// 1
```

<br>
<br>


## References

- [Data.List.isInfixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isInfixOf)
- [List-Extra.isInfixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isInfixOf)

[hasInfix]: https://github.com/nodef/extra-iterable/wiki/hasInfix
[searchInfix]: https://github.com/nodef/extra-iterable/wiki/searchInfix
[searchInfixRight]: https://github.com/nodef/extra-iterable/wiki/searchInfixRight
[searchInfixAll]: https://github.com/nodef/extra-iterable/wiki/searchInfixAll
[search]: https://github.com/nodef/extra-iterable/wiki/search
[scan]: https://github.com/nodef/extra-iterable/wiki/scan
[find]: https://github.com/nodef/extra-iterable/wiki/find
[:running:]: https://npm.runkit.com/@extra-iterable/search-infix-right
[:package:]: https://www.npmjs.com/package/@extra-iterable/search-infix-right
[:moon:]: https://www.npmjs.com/package/@extra-iterable/search-infix-right.min
[:ledger:]: https://unpkg.com/@extra-iterable/search-infix-right/
[:vhs:]: https://asciinema.org/a/339817
