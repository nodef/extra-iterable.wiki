Converts iterator to iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [from], [fromRange], [fromApply].
> Similar: [isIterator], [iterator], [from].

```javascript
iterable.from(x);
// x: an iterator
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2].values();
var xi = x[Symbol.iterator]();
[...iterable.from(xi)];
// [ 1, 2 ]
```

### references

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)

[from]: https://github.com/nodef/extra-iterable/wiki/from
[iterator]: https://github.com/nodef/extra-iterable/wiki/iterator
[:running:]: https://npm.runkit.com/@extra-iterable/from
[:package:]: https://www.npmjs.com/package/@extra-iterable/from
[:moon:]: https://www.npmjs.com/package/@extra-iterable/from.min
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[:ledger:]: https://unpkg.com/@extra-iterable/from/
[:vhs:]: https://asciinema.org/a/331153
