Arranges values in an order.
> Alternatives: [compare], [compare-update], [map], [map-update].

```javascript
array.sort$(x, [fn]);
// x:  an array (updated)
// fn: compare function (a, b)
// --> x
```

```javascript
const array = require('extra-array');

var x = [-3, -2, 1, 4];
array.sort$(x, (a, b) => Math.abs(a) - Math.abs(b));
// [ 1, -2, -3, 4 ]

x;
// [ 1, -2, -3, 4 ]

var x = ['B', 'D', 'a', 'c'];
array.sort$(x, (a, b) => a.toLowerCase().localeCompare(b.toLowerCase()));
// [ 'a', 'B', 'c', 'D' ]
```

### references

- [Array.prototype.sort(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)

[compare]: https://github.com/nodef/extra-array/wiki/sort
[compare-update]: https://github.com/nodef/extra-array/wiki/sort$
[map]: https://github.com/nodef/extra-array/wiki/sortOn
[map-update]: https://github.com/nodef/extra-array/wiki/sortOn$
