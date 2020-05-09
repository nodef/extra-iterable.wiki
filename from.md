Converts a one-time iterable to iterable. [:running:] [:vhs:] [:package:] [:moon:]
> Similar: [from], [iterator].

```javascript
iterable.from(x);
// x: an iterable
```

```javascript
const iterable = require('extra-iterable');

iterable.from([1, 2]);
// [1, 2]

iterable.from(new Set([1, 2]));
// Set(2) {1, 2}

iterable.from([1, 2].values());
// [1, 2]
```

### references

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)

[from]: https://github.com/nodef/extra-iterable/wiki/from
[iterator]: https://github.com/nodef/extra-iterable/wiki/iterator
[:running:]: https://npm.runkit.com/@extra-iterable/from
[:vhs:]: https://asciinema.org/a/AZWU07mRislVuXpgUqNtfF2h3
[:package:]: https://www.npmjs.com/package/@extra-iterable/from
[:moon:]: https://www.npmjs.com/package/@extra-iterable/from.min
