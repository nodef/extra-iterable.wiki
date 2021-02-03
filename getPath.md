Gets value at path in a nested iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [hasPath], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
iterable.getPath(x, p);
// x: a nested iterable
// p: path
```

```javascript
const iterable = require("extra-iterable");

var x = [[2, 4], 6, 8];
iterable.getPath(x, [1]);
// 6

iterable.getPath(x, [0, 1]);
// 4

iterable.getPath(x, [0, 1, 2]);
// undefined
```

<br>
<br>


## References

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[get]: https://github.com/nodef/extra-iterable/wiki/get
[getAll]: https://github.com/nodef/extra-iterable/wiki/getAll
[getPath]: https://github.com/nodef/extra-iterable/wiki/getPath
[hasPath]: https://github.com/nodef/extra-iterable/wiki/hasPath
[set]: https://github.com/nodef/extra-iterable/wiki/set
[remove]: https://github.com/nodef/extra-iterable/wiki/remove
[:running:]: https://npm.runkit.com/@extra-iterable/get-path
[:vhs:]: https://asciinema.org/a/343833
[:package:]: https://www.npmjs.com/package/@extra-iterable/get-path
[:moon:]: https://www.npmjs.com/package/@extra-iterable/get-path.min
[:ledger:]: https://unpkg.com/@extra-iterable/get-path/
