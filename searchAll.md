Finds indices of values passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [search], [searchRight], [searchAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
iterable.searchAll(x, ft);
// x:  an iterable
// ft: test function (v, i, x)
// --> indices of value
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
[...iterable.searchAll(x, v => v % 2 == 0)];
// [ 1, 3 ] ^     ^

[...iterable.searchAll(x, v => v % 2 == 1)];
// [ 0, 2, 4 ] ^     ^
```

<br>
<br>


## References

- [Data.List.findIndices: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:findIndices)
- [List-Extra.findIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#findIndices)

[findIndex]: https://github.com/nodef/extra-iterable/wiki/findIndex
[findIndices]: https://github.com/nodef/extra-iterable/wiki/findIndices
[find]: https://github.com/nodef/extra-iterable/wiki/find
[:running:]: https://npm.runkit.com/@extra-iterable/search-all
[:package:]: https://www.npmjs.com/package/@extra-iterable/search-all
[:moon:]: https://www.npmjs.com/package/@extra-iterable/search-all.min
[:ledger:]: https://unpkg.com/@extra-iterable/search-all/
[search]: https://github.com/nodef/extra-iterable/wiki/search
[searchRight]: https://github.com/nodef/extra-iterable/wiki/searchRight
[searchAll]: https://github.com/nodef/extra-iterable/wiki/searchAll
[scan]: https://github.com/nodef/extra-iterable/wiki/scan
[:vhs:]: https://asciinema.org/a/339814
