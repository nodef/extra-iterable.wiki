Segregate values by similarity.

> Alternatives: [partition], [partitionAs].<br>
> Similar: [count], [partition].

<br>

```javascript
function partitionAs(x, fm)
// x:  an array
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
xiterable.partitionAs(x, v => v % 2 == 0);
// → xiterable.Map(2) { false => [1, 3], true => [2, 4] }

var x = [1, 2, 3, 4, 5];
xiterable.partitionAs(x, v => v % 3);
// → xiterable.Map(3) { 1 => [1, 4], 2 => [2, 5], 0 => [3] }
```

<br>
<br>


## References

- [Data.List.partition: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:partition)


[partitionAs]: https://github.com/nodef/extra-iterable/wiki/partitionAs
[count]: https://github.com/nodef/extra-iterable/wiki/count
[partition]: https://github.com/nodef/extra-iterable/wiki/partition
