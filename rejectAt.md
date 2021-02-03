Discard the values at given indices.

> Alternatives: [reject], [rejectAt].<br>
> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
function rejectAt(x, is)
// x:  an iterable
// is: indices (sorted)
```

```javascript
const xiterable = require('extra-iterable');

var x = [2, 4, 6, 8];
[...xiterable.rejectAt(x, [1, 2])];
// → [2, 8]

[...xiterable.rejectAt(x, [1, 3])];
// → [2, 6]
```

<br>
<br>


## References

- [ist.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ist.html#xiterable.get(int))


[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[rejectAt]: https://github.com/nodef/extra-iterable/wiki/rejectAt
[map]: https://github.com/nodef/extra-iterable/wiki/map
