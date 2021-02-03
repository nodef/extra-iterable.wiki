Lists cartesian product of iterables. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [cartesianProduct], [zip].

<br>

```javascript
iterable.cartesianProduct(xs, [fm]);
// xs: iterables
// fm: map function (vs, i)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3];
var y = [10, 20, 30];
[...iterable.cartesianProduct([x, y])];
// [
//   [ 1, 10 ], [ 1, 20 ],
//   [ 1, 30 ], [ 2, 10 ],
//   [ 2, 20 ], [ 2, 30 ],
//   [ 3, 10 ], [ 3, 20 ],
//   [ 3, 30 ]
// ]

[...iterable.cartesianProduct([x, y], ([a, b]) => a + b)];
// [
//   11, 21, 31, 12, 22,
//   32, 13, 23, 33
// ]
```

<br>
<br>


## References

- [Data.Set.cartesianProduct: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:cartesianProduct)
- [List-Extra.cartesianProduct: elm](https://package.elm-lang.org/packages/elm-community/list-extra/latest/List-Extra#cartesianProduct)
- [itertools.product: Python](https://docs.python.org/3/library/itertools.html#itertools.product)
- [Guava.Lists: Java](https://guava.dev/releases/23.5-jre/api/docs/com/google/common/collect/Lists.html#cartesianProduct-java.util.List-)
- [fast-cartesian-product: @fisker](https://www.npmjs.com/package/fast-cartesian-product)
- [cartesian-product: @izaakschroeder](https://www.npmjs.com/package/cartesian-product)
- [cartesian: @alexindigo](https://www.npmjs.com/package/cartesian)

[:running:]: https://npm.runkit.com/@extra-iterable/cartesian-product
[:package:]: https://www.npmjs.com/package/@extra-iterable/cartesian-product
[:moon:]: https://www.npmjs.com/package/@extra-iterable/cartesian-product.min
[:ledger:]: https://unpkg.com/@extra-iterable/cartesian-product/
[cartesianProduct]: https://github.com/nodef/extra-iterable/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-iterable/wiki/zip
[:vhs:]: https://asciinema.org/a/339722
