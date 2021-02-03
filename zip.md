Combine values from iterables.

> Similar: [cartesianProduct], [zip].

<br>

```javascript
function zip(xs, fm, fe, vd?)
// xs: iterables
// fm: map function (vs, i, xs)
// fe: end function (dones) [some]
// vd: default value
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
var y = [4, 5];
[...xiterable.zip([x, y])];
// → [[1, 4], [2, 5]] (shortest)

[...xiterable.zip([x, y], ([a, b]) => a + b)];
// → [5, 7]

[...xiterable.zip([x, y], null, some)];
// → [[1, 4], [2, 5]] (shortest)

[...xiterable.zip([x, y], null, every, 0)];
// → [[1, 4], [2, 5], [3, 0]] (longest)

[...xiterable.zip([x, y], null, head, 0)];
// → [[1, 4], [2, 5], [3, 0]] (first)
```

<br>
<br>


## References

- [Data.List.zipWith: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [zip: Python](https://www.programiz.com/python-programming/methods/built-in/zip)
- [itertools.zip_longest: Python](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)


[zip]: https://github.com/nodef/extra-iterable/wiki/zip
[cartesianProduct]: https://github.com/nodef/extra-iterable/wiki/cartesianProduct
