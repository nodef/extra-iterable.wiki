Break iterable after test passes.

> Alternatives: [cut], [cutRight], [cutAt], [cutAtRight].<br>
> Similar: [cut], [split], [group].

<br>

```javascript
function cutRight(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.cutRight(x, v => v % 2 === 0)];
// → [[1, 2], [3, 4], [5]]

[...xiterable.cutRight(x, v => v % 2 === 1)];
// → [[1], [2, 3], [4, 5], []]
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
