Checks if value is many iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].<br>
> Similar: [isOnce], [isMany], [many].

<br>

```javascript
iterable.isMany(v);
// v: a value
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
iterable.isMany(x);
// true

iterable.isMany(x.values());
// false
```

[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[many]: https://github.com/nodef/extra-iterable/wiki/many
[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[:running:]: https://npm.runkit.com/@extra-iterable/is-many
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-many
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-many.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-many/
[:vhs:]: https://asciinema.org/a/339775
