Gets values except first. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [head], [tail], [init], [last].

<br>

```javascript
iterable.tail(x);
// x: an iterable
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3];
[...iterable.tail(x)];
// [ 2, 3 ]

var x = [1];
[...iterable.tail(x)];
// []
```

<br>
<br>


## References

- [Data.List.tail: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)
- [_.tail: lodash](https://lodash.com/docs/4.17.15#tail)

[head]: https://github.com/nodef/extra-iterable/wiki/head
[tail]: https://github.com/nodef/extra-iterable/wiki/tail
[init]: https://github.com/nodef/extra-iterable/wiki/init
[last]: https://github.com/nodef/extra-iterable/wiki/last
[:running:]: https://npm.runkit.com/@extra-iterable/tail
[:package:]: https://www.npmjs.com/package/@extra-iterable/tail
[:moon:]: https://www.npmjs.com/package/@extra-iterable/tail.min
[:ledger:]: https://unpkg.com/@extra-iterable/tail/
[:vhs:]: https://asciinema.org/a/339834
