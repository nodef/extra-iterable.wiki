Gets values at indices. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [get], [getAll].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
iterable.getAll(x, is);
// x:  an iterable
// is: indices (sorted)
```

```javascript
const iterable = require("extra-iterable");

var x = [2, 4, 6, 8];
[...iterable.getAll(x, [1, 2])];
// [ 4, 6 ]

[...iterable.getAll(x, [1, 3])];
// [ 4, 8 ]
```

<br>
<br>


## References

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[:running:]: https://npm.runkit.com/@extra-iterable/get-all
[:package:]: https://www.npmjs.com/package/@extra-iterable/get-all
[:moon:]: https://www.npmjs.com/package/@extra-iterable/get-all.min
[:ledger:]: https://unpkg.com/@extra-iterable/get-all/
[get]: https://github.com/nodef/extra-iterable/wiki/get
[getAll]: https://github.com/nodef/extra-iterable/wiki/getAll
[set]: https://github.com/nodef/extra-iterable/wiki/set
[remove]: https://github.com/nodef/extra-iterable/wiki/remove
[:vhs:]: https://asciinema.org/a/339755
