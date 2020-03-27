Finds largest value.
> Alternatives: [compare], [map].

```javascript
array.maxOn(x, [fn], [ths]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.maxOn(x);
// 2

array.maxOn(x, v => Math.abs(v));
// -4
```

### references

- [Math.max(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)

[compare]: https://github.com/nodef/extra-array/wiki/max
[map]: https://github.com/nodef/extra-array/wiki/maxOn
