Checks if iterables have no value in common.
> Alternatives: [compare], [map].

```javascript
iterable.isDisjoint(x, y, [fn]);
// x:  an iterable
// y:  another iterable
// fn: compare function (a, b)
// --> true if disjoint
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isDisjoint(x, [2, 5]);
// false

iterable.isDisjoint(x, [-2, -5]);
// true

iterable.isDisjoint(x, [-2, -5], (a, b) => Math.abs(a) - Math.abs(b));
// false
```

### references

- [Data.Set.disjoint(): Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:disjoint)
- [Set.isdisjoint(): Python](https://www.programiz.com/python-programming/methods/set/isdisjoint)

[compare]: https://github.com/nodef/extra-iterable/wiki/isDisjoint
[map]: https://github.com/nodef/extra-iterable/wiki/isDisjointOn
