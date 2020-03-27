Arranges values in an order.
> Alternatives: [compare], [compare-update], [map], [map-update].

```javascript
iterable.sortOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [-3, -2, 1, 4];
iterable.sortOn(x, v => Math.abs(v));
// [ 1, -2, -3, 4 ]

var x = ['B', 'D', 'a', 'c'];
iterable.sortOn(x, v => v.toLowerCase());
// [ 'a', 'B', 'c', 'D' ]
```

### references

- [Data.Sort.sortOn(): Haskell](https://hackage.haskell.org/package/sort-1.0.0.0/docs/Data-Sort.html#v:sortOn)

[compare]: https://github.com/nodef/extra-iterable/wiki/sort
[compare-update]: https://github.com/nodef/extra-iterable/wiki/sort$
[map]: https://github.com/nodef/extra-iterable/wiki/sortOn
[map-update]: https://github.com/nodef/extra-iterable/wiki/sortOn$
