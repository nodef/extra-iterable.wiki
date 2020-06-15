Finds indices of values passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [findIndex], [findIndices].<br>
> Similar: [find], [findIndex].

```javascript
iterable.findIndices(x, fn, [ths]);
// x:   an iterable
// fn:  test function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.findIndices(x, v => v % 2 == 0)];
// [ 1, 3 ] ^     ^

[...iterable.findIndices(x, v => v % 2 == 1)];
// [ 0, 2, 4 ] ^     ^
```

### references

- [Data.List.findIndices: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:findIndices)
- [List-Extra.findIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#findIndices)

[:running:]: https://npm.runkit.com/@extra-iterable/find-indices
[:package:]: https://www.npmjs.com/package/@extra-iterable/find-indices
[:moon:]: https://www.npmjs.com/package/@extra-iterable/find-indices.min
[:ledger:]: https://unpkg.com/@extra-iterable/find-indices/
[findIndex]: https://github.com/nodef/extra-iterable/wiki/findIndex
[findIndices]: https://github.com/nodef/extra-iterable/wiki/findIndices
[find]: https://github.com/nodef/extra-iterable/wiki/find
[:vhs:]: https://asciinema.org/a/331933
