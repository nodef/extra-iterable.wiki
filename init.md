Gets values except last. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [head], [tail], [init], [last].

<br>

```javascript
iterable.init(x);
// x: an iterable
```

```javascript
const iterable = require("extra-iterable");

[...iterable.init([1, 2, 3])];
// [1, 2]

[...iterable.init([1])];
// []
```

<br>
<br>


## References

- [Data.List.init: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:init)

[head]: https://github.com/nodef/extra-iterable/wiki/head
[tail]: https://github.com/nodef/extra-iterable/wiki/tail
[init]: https://github.com/nodef/extra-iterable/wiki/init
[last]: https://github.com/nodef/extra-iterable/wiki/last
[:running:]: https://npm.runkit.com/@extra-iterable/init
[:package:]: https://www.npmjs.com/package/@extra-iterable/init
[:moon:]: https://www.npmjs.com/package/@extra-iterable/init.min
[:ledger:]: https://unpkg.com/@extra-iterable/init/
[:vhs:]: https://asciinema.org/a/339762
