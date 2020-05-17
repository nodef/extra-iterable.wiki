Finds first value passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [left], [right], [all].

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
// 2              ^

iterable.find(x, v => v % 2 == 1);
// 1                 ^
```

### references

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)

[left]: https://github.com/nodef/extra-iterable/wiki/find
[right]: https://github.com/nodef/extra-iterable/wiki/findRight
[all]: https://github.com/nodef/extra-iterable/wiki/filter
[:running:]: https://npm.runkit.com/@extra-iterable/find
[:package:]: https://www.npmjs.com/package/@extra-iterable/find
[:moon:]: https://www.npmjs.com/package/@extra-iterable/find.min
[:ledger:]: https://unpkg.com/@extra-iterable/find/
[:vhs:]: https://asciinema.org/a/331146
