Finds smallest and largest values.
> Alternatives: [compare], [map].

```javascript
iterable.rangeOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
// --> [min, max]
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, -3, -4];
iterable.rangeOn(x);
// [-4, 2]

iterable.rangeOn(x, v => Math.abs(v));
// [1, -4]
```

### references

- [range(): MATLAB](https://www.mathworks.com/help/stats/range.html)

[compare]: https://github.com/nodef/extra-iterable/wiki/range
[map]: https://github.com/nodef/extra-iterable/wiki/rangeOn
