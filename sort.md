Arranges values in an order.
> Alternatives: [compare], [compare-update], [map], [map-update].

```javascript
iterable.sort(x, [fn]);
// x:  an iterable
// fn: compare function (a, b)
```

```javascript
const iterable = require('extra-iterable');

var x = [-2, -3, 1, 4];
iterable.sort(x);
// [ -3, -2, 1, 4 ]

iterable.sort(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 1, -2, -3, 4 ]

var x = ['D', 'B', 'a', 'c'];
iterable.sort(x);
// [ 'B', 'D', 'a', 'c' ]

iterable.sort(x, (a, b) => a.toLowerCase().localeCompare(b.toLowerCase()));
// [ 'a', 'B', 'c', 'D' ]
```

### references

- [iterable.prototype.sort(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/sort)
- [Data.Sort.sortBy(): Haskell](https://hackage.haskell.org/package/sort-1.0.0.0/docs/Data-Sort.html#v:sortBy)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[compare]: https://github.com/nodef/extra-iterable/wiki/sort
[compare-update]: https://github.com/nodef/extra-iterable/wiki/sort$
[map]: https://github.com/nodef/extra-iterable/wiki/sortOn
[map-update]: https://github.com/nodef/extra-iterable/wiki/sortOn$
