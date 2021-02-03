Segregate values by test result.

> Alternatives: [partition], [partitionAs].<br>
> Similar: [count], [partition].

<br>

```javascript
function partition(x, ft)
// x:  an array
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
xiterable.partition(x, v => v % 2 == 0);
// → [[2, 4], [1, 3]]

var x = [1, 2, 3, 4, 5];
xiterable.partition(x, v => v % 2 == 1);
// → [[1, 3, 5], [2, 4]]
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)


[partitionAs]: https://github.com/nodef/extra-iterable/wiki/partitionAs
[count]: https://github.com/nodef/extra-iterable/wiki/count
[partition]: https://github.com/nodef/extra-iterable/wiki/partition
