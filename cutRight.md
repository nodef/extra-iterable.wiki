Breaks iterable after test passes. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [cut], [cutRight], [cutAt], [cutAtRight].<br>
> Similar: [cut], [split], [group].

```javascript
iterable.cutRight(x, fn);
// x:  an iterable
// fn: test function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.cutRight(x, v => v % 2 === 0)];
// [ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]

[...iterable.cutRight(x, v => v % 2 === 1)];
// [ [ 1 ], [ 2, 3 ], [ 4, 5 ], [] ]
```

### references

- [Data.List.splitAt: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:splitAt)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)

[left]: https://github.com/nodef/extra-iterable/wiki/cut
[right]: https://github.com/nodef/extra-iterable/wiki/cutRight
[:running:]: https://npm.runkit.com/@extra-iterable/cut-right
[:package:]: https://www.npmjs.com/package/@extra-iterable/cut-right
[:moon:]: https://www.npmjs.com/package/@extra-iterable/cut-right.min
[:ledger:]: https://unpkg.com/@extra-iterable/cut-right/
[cut]: https://github.com/nodef/extra-iterable/wiki/cut
[cutRight]: https://github.com/nodef/extra-iterable/wiki/cutRight
[split]: https://github.com/nodef/extra-iterable/wiki/split
[:vhs:]: https://asciinema.org/a/331922
[cutAt]: https://github.com/nodef/extra-iterable/wiki/cutAt
[cutAtRight]: https://github.com/nodef/extra-iterable/wiki/cutAtRight
[group]: https://github.com/nodef/extra-iterable/wiki/group
