Checks if iterable has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [keys], [values], [entries].

```javascript
iterable.includes(x, v);
// x: an iterable
// v: search value
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3];
iterable.includes(x, 3);
// false

iterable.includes(x, -3);
// true
```

### references

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)

[keys]: https://github.com/nodef/extra-iterable/wiki/keys
[values]: https://github.com/nodef/extra-iterable/wiki/values
[entries]: https://github.com/nodef/extra-iterable/wiki/entries
[:running:]: https://npm.runkit.com/@extra-iterable/includes
[:package:]: https://www.npmjs.com/package/@extra-iterable/includes
[:moon:]: https://www.npmjs.com/package/@extra-iterable/includes.min
[:vhs:]: https://asciinema.org/a/328726
[:ledger:]: https://unpkg.com/@extra-iterable/includes/
