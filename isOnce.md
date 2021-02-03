Checks if value is once iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].<br>
> Similar: [isOnce], [isMany], [many].

<br>

```javascript
iterable.isOnce(v);
// v: a value
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
iterable.isOnce(x);
// false

iterable.isOnce(x.values());
// true
```

[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[many]: https://github.com/nodef/extra-iterable/wiki/many
[:running:]: https://npm.runkit.com/@extra-iterable/is-once
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-once
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-once.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-once/
[:vhs:]: https://asciinema.org/a/339776
