Breaks iterable after given indices. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [cut], [cutRight], [cutAt], [cutAtRight].<br>
> Similar: [cut], [split], [group].

```javascript
iterable.cutAtRight(x, is);
// x:  an iterable
// is: split indices (sorted)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.cutAtRight(x, [1, 3])];
// [ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]

[...iterable.cutAtRight(x, [0, 4])];
// [ [ 1 ], [ 2, 3, 4, 5 ], [] ]
```

### references

- [Data.List.splitAt: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:splitAt)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)

[left]: https://github.com/nodef/extra-iterable/wiki/cut
[right]: https://github.com/nodef/extra-iterable/wiki/cutRight
[cut]: https://github.com/nodef/extra-iterable/wiki/cut
[cutRight]: https://github.com/nodef/extra-iterable/wiki/cutRight
[split]: https://github.com/nodef/extra-iterable/wiki/split
[:running:]: https://npm.runkit.com/@extra-iterable/cut-at-right
[:package:]: https://www.npmjs.com/package/@extra-iterable/cut-at-right
[:moon:]: https://www.npmjs.com/package/@extra-iterable/cut-at-right.min
[:ledger:]: https://unpkg.com/@extra-iterable/cut-at-right/
[cutAt]: https://github.com/nodef/extra-iterable/wiki/cutAt
[cutAtRight]: https://github.com/nodef/extra-iterable/wiki/cutAtRight
[group]: https://github.com/nodef/extra-iterable/wiki/group
[:vhs:]: https://asciinema.org/a/339732
