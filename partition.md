Breaks array into values, by test.
> Alternatives: [compare], [map].

```javascript
array.partition(x, fn, [ths]);
// x:   an array
// fn:  test function (v, i, x)
// ths: this argument
// --> [[...satisfies], [...doesnt]]
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.partition(x, v => v % 2 == 0);
// [ [ 2, 4 ], [ 1, 3 ] ]

var x = [1, 2, 3, 4, 5];
array.partition(x, v => v % 2 == 1);
// [ [ 1, 3, 5 ], [ 2, 4 ] ]
```

### references

- [Data.List.partition(): Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)

[compare]: https://github.com/nodef/extra-array/wiki/partition
[map]: https://github.com/nodef/extra-array/wiki/partitionOn
