Segregates values by test result. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].

```javascript
iterable.partition(x, fn, [ths]);
// x:   an iterable
// fn:  test function (v, i, x)
// ths: this argument
// --> [satisfies, doesnt]
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.partition(x, v => v % 2 == 0);
// [ [ 2, 4 ], [ 1, 3 ] ]

var x = [1, 2, 3, 4, 5];
iterable.partition(x, v => v % 2 == 1);
// [ [ 1, 3, 5 ], [ 2, 4 ] ]
```

### references

- [Data.List.partition(): Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[compare]: https://github.com/nodef/extra-iterable/wiki/partition
[map]: https://github.com/nodef/extra-iterable/wiki/partitionOn
[:running:]: https://npm.runkit.com/@extra-iterable/partition
[:vhs:]: https://asciinema.org/a/iSIckZTf8Y0fTX8TKLGKcTwd9
[:package:]: https://www.npmjs.com/package/@extra-iterable/partition
[:moon:]: https://www.npmjs.com/package/@extra-iterable/partition.min
