Finds smallest value.
> Alternatives: [compare], [map].

```javascript
array.min(x, [fn]);
// x:  an array
// fn: compare function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.min(x);
// -4

array.min(x, (a, b) => Math.abs(a) - Math.abs(b));
// 1
```

### references

- [Math.min(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)

[compare]: https://github.com/nodef/extra-array/wiki/min
[map]: https://github.com/nodef/extra-array/wiki/minOn
