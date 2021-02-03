Finds indices of a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [searchValue], [searchValueRight], [searchValueAll].<br>
> Similar: [values], [hasValue], [searchValue].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
iterable.searchValueAll(x, v, [fc], [fm]);
// x:  an iterable
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> indices of value
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 2, 5];
[...iterable.searchValueAll(x, 2)];
// [ 1, 3 ] ^     ^

var x = [1, 2, 3, -2, 5];
[...iterable.searchValueAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b))];
// [ 1, 3 ] ^      ^

[...iterable.searchValueAll(x, 2, null, v => Math.abs(v))];
// [ 1, 3 ] ^      ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[search]: https://github.com/nodef/extra-iterable/wiki/search
[searchRight]: https://github.com/nodef/extra-iterable/wiki/searchRight
[searchAll]: https://github.com/nodef/extra-iterable/wiki/searchAll
[:running:]: https://npm.runkit.com/@extra-iterable/search-value-all
[:package:]: https://www.npmjs.com/package/@extra-iterable/search-value-all
[:moon:]: https://www.npmjs.com/package/@extra-iterable/search-value-all.min
[:ledger:]: https://unpkg.com/@extra-iterable/search-value-all/
[searchValue]: https://github.com/nodef/extra-iterable/wiki/searchValue
[searchValueRight]: https://github.com/nodef/extra-iterable/wiki/searchValueRight
[searchValueAll]: https://github.com/nodef/extra-iterable/wiki/searchValueAll
[scan]: https://github.com/nodef/extra-iterable/wiki/scan
[find]: https://github.com/nodef/extra-iterable/wiki/find
[:vhs:]: https://asciinema.org/a/339821
[values]: https://github.com/nodef/extra-iterable/wiki/values
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
