Finds index of leftmost value passing a test. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [left], [all].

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

- [Data.List.findIndices(): Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:findIndices)
- [List-Extra.findIndices(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#findIndices)

[left]: https://github.com/nodef/extra-iterable/wiki/findIndex
[all]: https://github.com/nodef/extra-iterable/wiki/findIndices
[:running:]: https://npm.runkit.com/@extra-iterable/find-index
[:vhs:]: https://asciinema.org/a/N3taGZ5N0VVD35UQhwwQFoMRq
[:package:]: https://www.npmjs.com/package/@extra-iterable/find-index
[:moon:]: https://www.npmjs.com/package/@extra-iterable/find-index.min
