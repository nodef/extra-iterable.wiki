Finds first value passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [find], [findRight].<br>
> Similar: [find], [findIndex].

```javascript
iterable.find(x, fn, [ths]);
// x:   an iterable
// fn:  test function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
iterable.find(x, v => v % 2 == 0);
// 2        ^

iterable.find(x, v => v % 2 == 1);
// 1     ^
```

### references

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)

[:running:]: https://npm.runkit.com/@extra-iterable/find
[:package:]: https://www.npmjs.com/package/@extra-iterable/find
[:moon:]: https://www.npmjs.com/package/@extra-iterable/find.min
[:ledger:]: https://unpkg.com/@extra-iterable/find/
[:vhs:]: https://asciinema.org/a/331146
[find]: https://github.com/nodef/extra-iterable/wiki/find
[findRight]: https://github.com/nodef/extra-iterable/wiki/findRight
[findIndex]: https://github.com/nodef/extra-iterable/wiki/findIndex
