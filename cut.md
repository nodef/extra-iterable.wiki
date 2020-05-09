Breaks iterable at given indices. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [left], [right].

```javascript
iterable.cut(x, is);
// x:  an iterable
// is: split indices (sorted)
// --> ...pieces
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.cut(x, [1, 3])];
// [[1], [2, 3], [4, 5]]

[...iterable.cut(x, [0, 4])];
// [[], [1, 2, 3, 4], [5]]
```

### references

- [Data.List.splitAt(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:splitAt)
- [Data.List.takeWhile(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:takeWhile)
- [Data.List.takeWhileEnd(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:takeWhileEnd)
- [Data.List.dropWhile(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:dropWhile)
- [Data.List.dropWhileEnd(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:dropWhileEnd)
- [Data.List.span(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:span)
- [Data.List.break(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:break)

[left]: https://github.com/nodef/extra-iterable/wiki/cut
[right]: https://github.com/nodef/extra-iterable/wiki/cutRight
[:running:]: https://npm.runkit.com/@extra-iterable/cut
[:vhs:]: https://asciinema.org/a/vlCmlSsB0npBYn6W8YrJ3r6Bu
[:package:]: https://www.npmjs.com/package/@extra-iterable/cut
[:moon:]: https://www.npmjs.com/package/@extra-iterable/cut.min
