Gives values of an iterable not present in another.
> Alternatives: [compare], [map].

```javascript
iterable.difference(x, y, [fn]);
// x:  an iterable
// y:  another iterable
// fn: compare function (a, b)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.difference(x, [2, 4])];
// [1, 3, 5]

[...iterable.difference(x, [-2, -4])];
// [1, 2, 3, 4, 5]

[...iterable.difference(x, [-2, -4], (a, b) => Math.abs(a) - Math.abs(b))];
// [1, 3, 5]
```

### references

- [Data.List.\\(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference(): Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference(): Python](https://www.programiz.com/python-programming/methods/set/difference)

[compare]: https://github.com/nodef/extra-iterable/wiki/difference
[map]: https://github.com/nodef/extra-iterable/wiki/differenceOn
