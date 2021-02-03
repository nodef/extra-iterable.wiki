Checks if value is iterator. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].<br>
> Similar: [isIterator], [iterator], [from].

<br>

```javascript
iterable.isIterator(v);
// v: a value
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2];
iterable.isIterator(x);
// false

iterable.isIterator(x[Symbol.iterator]());
// true

iterable.isIterator(x.values());
// true
```

<br>
<br>


## References

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)

[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[iterator]: https://github.com/nodef/extra-iterable/wiki/iterator
[from]: https://github.com/nodef/extra-iterable/wiki/from
[:running:]: https://npm.runkit.com/@extra-iterable/is-iterator
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-iterator
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-iterator.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-iterator/
[:vhs:]: https://asciinema.org/a/339773
