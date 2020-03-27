Checks if arrays have no value in common.
> Alternatives: [compare], [map].

```javascript
array.isDisjoint(x, y, [fn]);
// x:  an array
// y:  another array
// fn: compare function (a, b)
// --> true if disjoint
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isDisjoint(x, [2, 5]);
// false

array.isDisjoint(x, [-2, -5]);
// true

array.isDisjoint(x, [-2, -5], (a, b) => Math.abs(a) - Math.abs(b));
// false
```

### references

- [Data.Set.disjoint(): Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint(): Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)

[compare]: https://github.com/nodef/extra-array/wiki/isDisjoint
[map]: https://github.com/nodef/extra-array/wiki/isDisjointOn
