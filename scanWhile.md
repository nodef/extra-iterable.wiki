Scans from left, while a test passes. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [scanWhile], [scanWhileRight], [scanUntil], [scanUntilRight].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
iterable.scanWhile(x, ft);
// x:  an iterable
// ft: test function (v, i, x)
// --> index where test fails
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 1, 2, 2, 3, 3, 4, 4];
iterable.scanWhile(x, v => v % 2 !== 0);
// 2           ^

iterable.scanWhile(x, v => v % 3 !== 0);
// 4                 ^

iterable.scanWhile(x, v => v % 6 !== 0);
// 8                            ^
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)

[search]: https://github.com/nodef/extra-iterable/wiki/search
[searchRight]: https://github.com/nodef/extra-iterable/wiki/searchRight
[searchAll]: https://github.com/nodef/extra-iterable/wiki/searchAll
[:running:]: https://npm.runkit.com/@extra-iterable/scan-while
[:package:]: https://www.npmjs.com/package/@extra-iterable/scan-while
[:moon:]: https://www.npmjs.com/package/@extra-iterable/scan-while.min
[:ledger:]: https://unpkg.com/@extra-iterable/scan-while/
[scanWhile]: https://github.com/nodef/extra-iterable/wiki/scanWhile
[scanWhileRight]: https://github.com/nodef/extra-iterable/wiki/scanWhileRight
[scanUntil]: https://github.com/nodef/extra-iterable/wiki/scanUntil
[scanUntilRight]: https://github.com/nodef/extra-iterable/wiki/scanUntilRight
[scan]: https://github.com/nodef/extra-iterable/wiki/scan
[find]: https://github.com/nodef/extra-iterable/wiki/find
[:vhs:]: https://asciinema.org/a/339811
