Exchanges two values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
iterable.swap(x, i, j);
// x: an iterable
// i: an index
// j: another index
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
[...iterable.swap(x, 0, 1)];
// [ 2, 1, 3, 4 ]

[...iterable.swap(x, 0, 3)];
// [ 4, 2, 3, 1 ]
```

<br>
<br>


## References

- [List-Extra.swapAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)
- [Collections.swap: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap: @alferov](https://www.npmjs.com/package/pure-swap)

[:running:]: https://npm.runkit.com/@extra-iterable/swap
[:package:]: https://www.npmjs.com/package/@extra-iterable/swap
[:moon:]: https://www.npmjs.com/package/@extra-iterable/swap.min
[:ledger:]: https://unpkg.com/@extra-iterable/swap/
[:vhs:]: https://asciinema.org/a/339832
