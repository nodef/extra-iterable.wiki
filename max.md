Finds largest value.
> Alternatives: [compare], [map].

```javascript
array.max(x, [fn]);
// x:  an array
// fn: compare function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.max(x);
// 2

array.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// -4
```

### references

- [Math.max(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)

[compare]: https://github.com/nodef/extra-array/wiki/max
[map]: https://github.com/nodef/extra-array/wiki/maxOn
