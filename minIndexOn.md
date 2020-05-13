Finds index of smallest value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.minOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.minIndexOn(x);
// 3                ^

iterable.minIndexOn(x, v => Math.abs(v));
// 0     ^
```

### references

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[compare]: https://github.com/nodef/extra-iterable/wiki/minIndex
[map]: https://github.com/nodef/extra-iterable/wiki/minIndexOn
