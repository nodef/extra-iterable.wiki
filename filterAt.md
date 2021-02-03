Keeps the values at given indices. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [filter], [filterAt].<br>
> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
iterable.filterAt(x, is);
// x:  an iterable
// is: indices
```

```javascript
const iterable = require("extra-iterable");

var x = [2, 4, 6, 8];
[...iterable.filterAt(x, [1, 2])];
// [ 4, 6 ]

[...iterable.filterAt(x, [1, 3])];
// [ 4, 8 ]
```

<br>
<br>


## References

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[get]: https://github.com/nodef/extra-iterable/wiki/get
[getAll]: https://github.com/nodef/extra-iterable/wiki/getAll
[set]: https://github.com/nodef/extra-iterable/wiki/set
[:running:]: https://npm.runkit.com/@extra-iterable/filter-at
[:package:]: https://www.npmjs.com/package/@extra-iterable/filter-at
[:moon:]: https://www.npmjs.com/package/@extra-iterable/filter-at.min
[:ledger:]: https://unpkg.com/@extra-iterable/filter-at/
[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[filterAt]: https://github.com/nodef/extra-iterable/wiki/filterAt
[map]: https://github.com/nodef/extra-iterable/wiki/map
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[:vhs:]: https://asciinema.org/a/339744
