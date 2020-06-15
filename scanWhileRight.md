Scans while a test passes, from right. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [scanWhile], [scanWhileRight], [scanUntil], [scanUntilRight].<br>
> Similar: [search], [scan], [find].

```javascript
iterable.scanWhileRight(x, fn);
// x:  an iterable
// fn: test function (v, i, x)
// --> first index where test passes till end
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 2, 5];
iterable.searchRight(x, 2);
// 3              ^

var x = [1, 2, 3, -2, 5];
iterable.searchRight(x, 2, (a, b) => Math.abs(a) - Math.abs(b));
// 3               ^

iterable.searchRight(x, 2, null, v => Math.abs(v));
// 3               ^
```

### references

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[search]: https://github.com/nodef/extra-iterable/wiki/search
[searchRight]: https://github.com/nodef/extra-iterable/wiki/searchRight
[searchAll]: https://github.com/nodef/extra-iterable/wiki/searchAll
[:vhs:]: https://asciinema.org/a/331997
[:running:]: https://npm.runkit.com/@extra-iterable/scan-while-right
[:package:]: https://www.npmjs.com/package/@extra-iterable/scan-while-right
[:moon:]: https://www.npmjs.com/package/@extra-iterable/scan-while-right.min
[:ledger:]: https://unpkg.com/@extra-iterable/scan-while-right/
[scanWhile]: https://github.com/nodef/extra-iterable/wiki/scanWhile
[scanWhileRight]: https://github.com/nodef/extra-iterable/wiki/scanWhileRight
[scanUntil]: https://github.com/nodef/extra-iterable/wiki/scanUntil
[scanUntilRight]: https://github.com/nodef/extra-iterable/wiki/scanUntilRight
[scan]: https://github.com/nodef/extra-iterable/wiki/scan
[find]: https://github.com/nodef/extra-iterable/wiki/find
