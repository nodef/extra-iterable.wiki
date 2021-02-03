Gets index range of part of iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
iterable.indexRange(x, [i], [I]);
// x: an iterable
// i: start index (-ve: from right) (0)
// I: end index (-ve: from right) (X)
// --> [start index, end index]
```

```javascript
const iterable = require("extra-iterable");

var x = [2, 4, 6, 8];
iterable.indexRange(x, 1);
// [1, 4]

iterable.indexRange(x, 1, -1);
// [1, 3]

iterable.indexRange(x, 1, -10);
// [1, 1]
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[:running:]: https://npm.runkit.com/@extra-iterable/index-range
[:package:]: https://www.npmjs.com/package/@extra-iterable/index-range
[:moon:]: https://www.npmjs.com/package/@extra-iterable/index-range.min
[:ledger:]: https://unpkg.com/@extra-iterable/index-range/
[index]: https://github.com/nodef/extra-iterable/wiki/index
[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[size]: https://github.com/nodef/extra-iterable/wiki/size
[isEmpty]: https://github.com/nodef/extra-iterable/wiki/isEmpty
[:vhs:]: https://asciinema.org/a/339761
