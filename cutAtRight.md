Break iterable after given indices.

> Alternatives: [cut], [cutRight], [cutAt], [cutAtRight].<br>
> Similar: [cut], [split], [group].

<br>

```javascript
function cutAtRight(x, is)
// x:  an iterable
// is: split indices (sorted)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.cutAtRight(x, [1, 3])];
// → [[1, 2], [3, 4], [5]]

[...xiterable.cutAtRight(x, [0, 4])];
// → [[1], [2, 3, 4, 5], []]
```

<br>
<br>


## References

- [Data.List.splitAt: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:splitAt)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)


[cutRight]: https://github.com/nodef/extra-iterable/wiki/cutRight
[split]: https://github.com/nodef/extra-iterable/wiki/split
[cutAt]: https://github.com/nodef/extra-iterable/wiki/cutAt
[cutAtRight]: https://github.com/nodef/extra-iterable/wiki/cutAtRight
[group]: https://github.com/nodef/extra-iterable/wiki/group
[cut]: https://github.com/nodef/extra-iterable/wiki/cut
