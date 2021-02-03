Gets zero-based index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
iterable.index(x, [i]);
// x: an iterable
// i: index (-ve: from right) (0)
```

```javascript
const iterable = require("extra-iterable");

var x = [2, 4, 6, 8];
iterable.index(x, 1);
// 1

iterable.index(x, -1);
// 3

iterable.index(x, -10);
// 0
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[index]: https://github.com/nodef/extra-iterable/wiki/index
[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[:running:]: https://npm.runkit.com/@extra-iterable/index
[:package:]: https://www.npmjs.com/package/@extra-iterable/index
[:moon:]: https://www.npmjs.com/package/@extra-iterable/index.min
[:ledger:]: https://unpkg.com/@extra-iterable/index/
[size]: https://github.com/nodef/extra-iterable/wiki/size
[isEmpty]: https://github.com/nodef/extra-iterable/wiki/isEmpty
[:vhs:]: https://asciinema.org/a/339759
