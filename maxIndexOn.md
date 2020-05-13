Finds largest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.maxOn(x, [fn], [ths]);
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
