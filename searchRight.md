Searches a value from right. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [left], [right], [all].

```javascript
iterable.searchRight(x, v, [fn]);
// x:  an iterable
// v:  search value
// fn: compare function (a, b)
// --> index of value, -1 if not found
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 2, 5];
iterable.searchRight(x, 2);
// 3              ^

var x = [1, 2, 3, -2, 5];
iterable.searchRight(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// 3               ^
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[left]: https://github.com/nodef/extra-iterable/wiki/search
[right]: https://github.com/nodef/extra-iterable/wiki/searchRight
[all]: https://github.com/nodef/extra-iterable/wiki/searchAll
[:running:]: https://npm.runkit.com/@extra-iterable/search-right
[:package:]: https://www.npmjs.com/package/@extra-iterable/search-right
[:moon:]: https://www.npmjs.com/package/@extra-iterable/search-right.min
[:vhs:]: https://asciinema.org/a/328778
[:ledger:]: https://unpkg.com/@extra-iterable/search-right/
