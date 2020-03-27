Finds smallest and largest values.
> Alternatives: [compare], [map].

```javascript
array.rangeOn(x, [fn]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, -3, -4];
array.rangeOn(x);
// [-4, 2]

array.rangeOn(x, v => Math.abs(v));
// [1, -4]
```

### references

- [range(): MATLAB](https://www.mathworks.com/help/stats/range.html)

[compare]: https://github.com/nodef/extra-array/wiki/range
[map]: https://github.com/nodef/extra-array/wiki/rangeOn
