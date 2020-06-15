Finds index of first value passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [findIndex], [findIndices].<br>
> Similar: [find], [findIndex].

```javascript
iterable.findIndex(x, fn, [ths]);
// x:   an iterable
// fn:  test function (v, i, x)
// ths: this argument
// --> index of value, -1 if not found
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
iterable.findIndex(x, v => v % 2 == 0);
// 1        ^

iterable.findIndex(x, v => v % 2 == 1);
// 0     ^
```

### references

- [Data.List.findIndex: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:findIndex)
- [List-Extra.findIndex: elm](hhttps://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#findIndex)

[:running:]: https://npm.runkit.com/@extra-iterable/find-index
[:package:]: https://www.npmjs.com/package/@extra-iterable/find-index
[:moon:]: https://www.npmjs.com/package/@extra-iterable/find-index.min
[:ledger:]: https://unpkg.com/@extra-iterable/find-index/
[findIndex]: https://github.com/nodef/extra-iterable/wiki/findIndex
[findIndices]: https://github.com/nodef/extra-iterable/wiki/findIndices
[find]: https://github.com/nodef/extra-iterable/wiki/find
[:vhs:]: https://asciinema.org/a/331932
