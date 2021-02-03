Counts the number of values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
iterable.length(x, [i], [I]);
// x: an iterable
// i: start index (0)
// I: end index (X)
```

```javascript
const iterable = require("extra-iterable");

var x = [2, 4, 6, 8];
iterable.length(x);
// 4

iterable.length(x, 1);
// 3

iterable.length(x, 1, 3);
// 2
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)

[index]: https://github.com/nodef/extra-iterable/wiki/index
[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[length]: https://github.com/nodef/extra-iterable/wiki/length
[:running:]: https://npm.runkit.com/@extra-iterable/length
[:package:]: https://www.npmjs.com/package/@extra-iterable/length
[:moon:]: https://www.npmjs.com/package/@extra-iterable/length.min
[:ledger:]: https://unpkg.com/@extra-iterable/length/
[isEmpty]: https://github.com/nodef/extra-iterable/wiki/isEmpty
[:vhs:]: https://asciinema.org/a/339789
[size]: https://github.com/nodef/extra-iterable/wiki/size
