Gives iterator for iterable. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
iterable.iterator(x);
// x: an iterable
```

```javascript
const iterable = require('extra-iterable');

iterable.iterator([1, 2]);
// Iterator [1, 2]

iterable.iterator(new Set([1, 2]));
// Iterator [1, 2]

iterable.iterator([1, 2].values());
// Iterator [1, 2]
```

### references

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)

[is]: https://github.com/nodef/extra-iterable/wiki/is
[isList]: https://github.com/nodef/extra-iterable/wiki/isList
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[:running:]: https://npm.runkit.com/@extra-iterable/iterator
[:vhs:]: https://asciinema.org/a/Awc37WIzXIRxzowckDDiXoDo0
[:package:]: https://www.npmjs.com/package/@extra-iterable/iterator
[:moon:]: https://www.npmjs.com/package/@extra-iterable/iterator.min
