Finds value passing a test, from right. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [find], [findRight], [findAll].<br>
> Similar: [search], [scan], [find].

```javascript
iterable.findRight(x, fn);
// x:  an iterable
// fn: test function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
iterable.findRight(x, v => v % 2 == 0);
// 4              ^

iterable.findRight(x, v => v % 2 == 1);
// 5                 ^
```

### references

- [Data.List.find: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:find)
- [List-Extra.find: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#find)


[:running:]: https://npm.runkit.com/@extra-iterable/find-right
[:package:]: https://www.npmjs.com/package/@extra-iterable/find-right
[:moon:]: https://www.npmjs.com/package/@extra-iterable/find-right.min
[:ledger:]: https://unpkg.com/@extra-iterable/find-right/
[find]: https://github.com/nodef/extra-iterable/wiki/find
[findRight]: https://github.com/nodef/extra-iterable/wiki/findRight
[findIndex]: https://github.com/nodef/extra-iterable/wiki/findIndex
[:vhs:]: https://asciinema.org/a/331934
[findAll]: https://github.com/nodef/extra-iterable/wiki/findAll
[search]: https://github.com/nodef/extra-iterable/wiki/search
[scan]: https://github.com/nodef/extra-iterable/wiki/scan
