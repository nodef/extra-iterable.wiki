Finds index of largest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [max], [maxIndex].<br>
> Similar: [min], [max], [range].

```javascript
iterable.maxIndex(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.maxIndex(x);
// 1        ^

iterable.maxIndex(x, (a, b) => Math.abs(a) - Math.abs(b));
// 3                ^

iterable.maxIndex(x, null, v => Math.abs(v));
// 3                ^
```

### references

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)

[:running:]: https://npm.runkit.com/@extra-iterable/max-index
[:package:]: https://www.npmjs.com/package/@extra-iterable/max-index
[:moon:]: https://www.npmjs.com/package/@extra-iterable/max-index.min
[:ledger:]: https://unpkg.com/@extra-iterable/max-index/
[max]: https://github.com/nodef/extra-iterable/wiki/max
[maxIndex]: https://github.com/nodef/extra-iterable/wiki/maxIndex
[min]: https://github.com/nodef/extra-iterable/wiki/min
[range]: https://github.com/nodef/extra-iterable/wiki/range
[:vhs:]: https://asciinema.org/a/331980
