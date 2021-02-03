Sets value at index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [get], [set], [remove].

<br>

```javascript
iterable.set(x, i, v);
// x: an iterable
// i: index
// v: value
```

```javascript
const iterable = require("extra-iterable");

var x = [2, 4, 6, 8];
[...iterable.set(x, 1, 40)];
// [ 2, 40, 6, 8 ]

[...iterable.set(x, 3, 80)];
// [ 2, 4, 6, 80 ]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))

[:running:]: https://npm.runkit.com/@extra-iterable/set
[:package:]: https://www.npmjs.com/package/@extra-iterable/set
[:moon:]: https://www.npmjs.com/package/@extra-iterable/set.min
[:ledger:]: https://unpkg.com/@extra-iterable/set/
[get]: https://github.com/nodef/extra-iterable/wiki/get
[set]: https://github.com/nodef/extra-iterable/wiki/set
[remove]: https://github.com/nodef/extra-iterable/wiki/remove
[:vhs:]: https://asciinema.org/a/339823
