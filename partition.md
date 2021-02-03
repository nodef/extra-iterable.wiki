Segregates values by test result. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [partition], [partitionAs].<br>
> Similar: [count], [partition].

<br>

```javascript
iterable.partition(x, ft);
// x:  an iterable
// ft: test function (v, i, x)
// --> [satisfies, doesnt]
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
iterable.partition(x, v => v % 2 == 0);
// [ [ 2, 4 ], [ 1, 3 ] ]

var x = [1, 2, 3, 4, 5];
iterable.partition(x, v => v % 2 == 1);
// [ [ 1, 3, 5 ], [ 2, 4 ] ]
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-iterable/wiki/partition
[partitionAs]: https://github.com/nodef/extra-iterable/wiki/partitionAs
[:running:]: https://npm.runkit.com/@extra-iterable/partition
[:package:]: https://www.npmjs.com/package/@extra-iterable/partition
[:moon:]: https://www.npmjs.com/package/@extra-iterable/partition.min
[:ledger:]: https://unpkg.com/@extra-iterable/partition/
[group]: https://github.com/nodef/extra-iterable/wiki/group
[count]: https://github.com/nodef/extra-iterable/wiki/count
[:vhs:]: https://asciinema.org/a/339796
