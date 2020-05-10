Checks if value is list (not string). [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].

```javascript
iterable.isList(v);
// v: a value
```

```javascript
const iterable = require('extra-iterable');

iterable.isList([1, 2]);
// true

iterable.isList('ab');
// false

iterable.isList(1);
// false
```

[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[:running:]: https://npm.runkit.com/@extra-iterable/is-list
[:vhs:]: https://asciinema.org/a/EdMyPpxdBp0rWKOROPLDE46rq
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-list
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-list.min
