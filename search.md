Searches a value from left. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [search], [searchRight], [searchAll].

```javascript
iterable.search(x, v, [fc], [fm]);
// x:  an iterable
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, i, x)
// --> index of value, -1 if not found
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 2, 5];
iterable.search(x, 2);
// 1        ^

var x = [1, -2, 3, 2, 5];
iterable.search(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// 1         ^

var x = [1, -2, 3, 2, 5];
iterable.search(x, 2, null, v => Math.abs(v));
// 1         ^
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[:running:]: https://npm.runkit.com/@extra-iterable/search
[:package:]: https://www.npmjs.com/package/@extra-iterable/search
[:moon:]: https://www.npmjs.com/package/@extra-iterable/search.min
[:ledger:]: https://unpkg.com/@extra-iterable/search/
[:vhs:]: https://asciinema.org/a/331210
[search]: https://github.com/nodef/extra-iterable/wiki/search
[searchRight]: https://github.com/nodef/extra-iterable/wiki/searchRight
[searchAll]: https://github.com/nodef/extra-iterable/wiki/searchAll
