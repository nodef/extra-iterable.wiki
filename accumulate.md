Produce accumulating values.

> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
function accumulate(x, fr, acc?)
// x:   an iterable
// fr:  reduce function (acc, v, i, x)
// acc: initial value
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
[...xiterable.accumulate(x, (acc, v) => acc+v)];
// → [1, 3, 6, 10]

[...xiterable.accumulate(x, (acc, v) => acc+v, 100)];
// → [101, 103, 106, 110]
```

<br>
<br>


## References

- [Data.List.scanl: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:scanl)
- [itertools.accumulate: Python](https://docs.python.org/3/library/itertools.html#itertools.accumulate)


[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[map]: https://github.com/nodef/extra-iterable/wiki/map
