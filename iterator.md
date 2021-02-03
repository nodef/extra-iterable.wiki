Gives iterator for iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [isIterator], [iterator], [from].

<br>

```javascript
iterable.iterator(x);
// x: an iterable
```

```javascript
const iterable = require("extra-iterable");

iterable.iterator([1, 2]);
// Object [Array Iterator] {}

iterable.iterator(new Set([1, 2]));
// [Set Iterator] { 1, 2 }
```

<br>
<br>


## References

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)

[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[iterator]: https://github.com/nodef/extra-iterable/wiki/iterator
[from]: https://github.com/nodef/extra-iterable/wiki/from
[:running:]: https://npm.runkit.com/@extra-iterable/iterator
[:package:]: https://www.npmjs.com/package/@extra-iterable/iterator
[:moon:]: https://www.npmjs.com/package/@extra-iterable/iterator.min
[:ledger:]: https://unpkg.com/@extra-iterable/iterator/
[:vhs:]: https://asciinema.org/a/339782
