Gives values of an array not present in another.
> Alternatives: [compare], [map].

```javascript
array.differenceOn(x, y, [fn], [ths]);
// x:   an array
// y:   another array
// fn:  map function (v, i, x)
// ths: this argument
 ```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.differenceOn(x, [2, 4]);
// [1, 3, 5]

array.differenceOn(x, [-2, -4]);
// [1, 2, 3, 4, 5]

array.differenceOn(x, [-2, -4], v => Math.abs(v));
// [1, 3, 5]
```

### references

- [Data.List.\\(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:-92--92-)
- [Data.Set.difference(): Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:difference)
- [Set.difference(): Python](https://www.programiz.com/python-programming/methods/set/difference)

[compare]: https://github.com/nodef/extra-array/wiki/difference
[map]: https://github.com/nodef/extra-array/wiki/differenceOn
