Gives values present in both arrays.
> Alternatives: [compare], [map].

```javascript
array.intersection(x, y, [fn]);
// x:  an array
// y:  another array
// fn: compare function (a, b)
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.intersection(x, [2, 3, 5]);
// [2, 3]

array.intersection(x, [-2, -3, -5], (a, b) => Math.abs(a) - Math.abs(b));
// [2, 3]
```

### references

- [Data.Set.intersection(): Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:intersection)
- [Set.intersection(): Python](https://www.programiz.com/python-programming/methods/set/intersection)

[compare]: https://github.com/nodef/extra-array/wiki/intersection
[map]: https://github.com/nodef/extra-array/wiki/intersectionOn
