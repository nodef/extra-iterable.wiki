Keep the values at given indices.

> Alternatives: [filter], [filterAt].<br>
> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
function filterAt(x, is)
// x:  an iterable
// is: indices (sorted)
```

```javascript
const xiterable = require('extra-iterable');

var x = [2, 4, 6, 8];
[...xiterable.filterAt(x, [1, 2])];
// → [4, 6]

[...xiterable.filterAt(x, [1, 3])];
// → [4, 8]
```

<br>
<br>


## References

- [ist.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ist.html#xiterable.get(int))


[filterAt]: https://github.com/nodef/extra-iterable/wiki/filterAt
[map]: https://github.com/nodef/extra-iterable/wiki/map
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[filter]: https://github.com/nodef/extra-iterable/wiki/filter
