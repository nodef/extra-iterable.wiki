Gives values present in both arrays.
> Alternatives: [compare], [map].

```javascript
array.intersectionOn(x, y, [fn], [ths]);
// x:   an array
// y:   another array
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.intersectionOn(x, [2, 3, 5]);
// [2, 3]

array.intersectionOn(x, [-2, -3, -5], v => Math.abs(v));
// [2, 3]
```

### references

- [Data.Set.intersection(): Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection(): Python](https://www.programiz.com/python-programming/methods/set/intersection)

[compare]: https://github.com/nodef/extra-array/wiki/intersection
[map]: https://github.com/nodef/extra-array/wiki/intersectionOn
