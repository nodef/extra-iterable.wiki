Gets zero-based index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [index], [indexRange], [length].

```javascript
iterable.index(x, [i]);
// x: an iterable
// i: index (-ve: from right) (0)
```

```javascript
const iterable = require('extra-iterable');

var x = [2, 4, 6, 8];
iterable.index(x, 1);
// 1

iterable.index(x, -1);
// 3

iterable.index(x, -10);
// 0
```

### references

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[index]: https://github.com/nodef/extra-iterable/wiki/index
[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[length]: https://github.com/nodef/extra-iterable/wiki/length
[:running:]: https://npm.runkit.com/@extra-iterable/index
[:package:]: https://www.npmjs.com/package/@extra-iterable/index
[:moon:]: https://www.npmjs.com/package/@extra-iterable/index.min
[:vhs:]: https://asciinema.org/a/328727
[:ledger:]: https://unpkg.com/@extra-iterable/index/
