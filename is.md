Checks if value is iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].

<br>

```javascript
iterable.is(v);
// v: a value
```

```javascript
const iterable = require("extra-iterable");

iterable.is([1, 2]);
// true

iterable.is("ab");
// true

iterable.is(1);
// false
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
[:running:]: https://npm.runkit.com/@extra-iterable/is
[:package:]: https://www.npmjs.com/package/@extra-iterable/is
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is.min
[:ledger:]: https://unpkg.com/@extra-iterable/is/
[:vhs:]: https://asciinema.org/a/339768
