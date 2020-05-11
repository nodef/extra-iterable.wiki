Converts a once iterable to many. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [isOnce], [isMany], [many].

```javascript
iterable.many(x);
// x: an iterable
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2].values();
[...x, ...x];
// [ 1, 2 ]
// ("x" cant be iterated multiple times)

var x = [1, 2].values();
var y = iterable.many(x);
[...y, ...y];
// [ 1, 2, 1, 2 ]
// ("y" can be)
```

[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[many]: https://github.com/nodef/extra-iterable/wiki/many
[:running:]: https://npm.runkit.com/@extra-iterable/many
[:package:]: https://www.npmjs.com/package/@extra-iterable/many
[:moon:]: https://www.npmjs.com/package/@extra-iterable/many.min
[:vhs:]: https://asciinema.org/a/328759
[:ledger:]: https://unpkg.com/@extra-iterable/many/
