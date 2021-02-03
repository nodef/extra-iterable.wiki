Finds index of first value passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [search], [searchRight], [searchAll].<br>
> Similar: [search], [searchValue], [searchInfix], [searchSubsequence].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
iterable.search(x, ft);
// x:  an iterable
// ft: test function (v, i, x)
// --> index of value, -1 if not found
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
iterable.search(x, v => v % 2 == 0);
// 1        ^

iterable.search(x, v => v % 2 == 1);
// 0     ^
```

<br>
<br>


## References

- [Data.List.findIndex: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:findIndex)
- [List-Extra.findIndex: elm](hhttps://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#findIndex)

[findIndex]: https://github.com/nodef/extra-iterable/wiki/findIndex
[findIndices]: https://github.com/nodef/extra-iterable/wiki/findIndices
[find]: https://github.com/nodef/extra-iterable/wiki/find
[:running:]: https://npm.runkit.com/@extra-iterable/search
[:package:]: https://www.npmjs.com/package/@extra-iterable/search
[:moon:]: https://www.npmjs.com/package/@extra-iterable/search.min
[:ledger:]: https://unpkg.com/@extra-iterable/search/
[search]: https://github.com/nodef/extra-iterable/wiki/search
[searchRight]: https://github.com/nodef/extra-iterable/wiki/searchRight
[searchAll]: https://github.com/nodef/extra-iterable/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-iterable/wiki/searchValue
[searchInfix]: https://github.com/nodef/extra-iterable/wiki/searchInfix
[searchSubsequence]: https://github.com/nodef/extra-iterable/wiki/searchSubsequence
[scan]: https://github.com/nodef/extra-iterable/wiki/scan
[:vhs:]: https://asciinema.org/a/339813
