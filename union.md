Gives values present in any iterable.
> Alternatives: [compare], [compare-update], [map], [map-update].

```javascript
iterable.union(x, y, [fn]);
// x:  an iterable
// y:  another iterable
// fn: compare function (a, b)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.union(x, [2, 3, 5]);
// [1, 2, 3, 4, 5]

var x = [1, 2, 3, 4];
iterable.union(x, [-2, -3, -5], (a, b) => Math.abs(a) - Math.abs(b));
// [1, 2, 3, 4, -5]
```

### references

- [_.union(): lodash](https://lodash.com/docs/4.17.15#union)
- [Data.Set.union(): Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union(): Python](https://www.programiz.com/python-programming/methods/set/union)

[compare]: https://github.com/nodef/extra-iterable/wiki/union
[compare-update]: https://github.com/nodef/extra-iterable/wiki/union$
[map]: https://github.com/nodef/extra-iterable/wiki/unionOn
[map-update]: https://github.com/nodef/extra-iterable/wiki/unionOn$
