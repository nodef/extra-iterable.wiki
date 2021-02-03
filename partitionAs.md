Segregates values by similarity. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [partition], [partitionAs].<br>
> Similar: [count], [partition].

<br>

```javascript
iterable.partitionAs(x, [fm]);
// x:  an iterable
// fm: map function (v, i, x)
// --> Map {key => values}
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
iterable.partitionAs(x, v => v % 2 == 0);
// Map(2) { false => [ 1, 3 ], true => [ 2, 4 ] }

var x = [1, 2, 3, 4, 5];
iterable.partitionAs(x, v => v % 3);
// Map(3) { 1 => [ 1, 4 ], 2 => [ 2, 5 ], 0 => [ 3 ] }
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[partition]: https://github.com/nodef/extra-iterable/wiki/partition
[partitionAs]: https://github.com/nodef/extra-iterable/wiki/partitionAs
[:running:]: https://npm.runkit.com/@extra-iterable/partition-as
[:package:]: https://www.npmjs.com/package/@extra-iterable/partition-as
[:moon:]: https://www.npmjs.com/package/@extra-iterable/partition-as.min
[:ledger:]: https://unpkg.com/@extra-iterable/partition-as/
[group]: https://github.com/nodef/extra-iterable/wiki/group
[count]: https://github.com/nodef/extra-iterable/wiki/count
[:vhs:]: https://asciinema.org/a/339797
