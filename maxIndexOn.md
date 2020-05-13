Finds index of largest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.maxIndexOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.maxIndexOn(x);
// 1        ^

iterable.maxIndexOn(x, v => Math.abs(v));
// 3                ^
```

### references

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)

[compare]: https://github.com/nodef/extra-iterable/wiki/maxIndex
[map]: https://github.com/nodef/extra-iterable/wiki/maxIndexOn
[:running:]: https://npm.runkit.com/@extra-iterable/max-index-on
[:vhs:]: https://asciinema.org/a/329742
[:package:]: https://www.npmjs.com/package/@extra-iterable/max-index-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/max-index-on.min
[:ledger:]: https://unpkg.com/@extra-iterable/max-index-on/
