Breaks iterable into chunks of given size. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
iterable.chunk(x, [n], [s]);
// x: an iterable
// n: chunk size (1)
// s: chunk step (n)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5, 6, 7, 8];
[...iterable.chunk(x, 3)];
// [ [ 1, 2, 3 ], [ 4, 5, 6 ], [ 7, 8 ] ]

[...iterable.chunk(x, 2, 3)];
// [ [ 1, 2 ], [ 4, 5 ], [ 7, 8 ] ]

[...iterable.chunk(x, 4, 3)];
// [ [ 1, 2, 3, 4 ], [ 4, 5, 6, 7 ], [ 7, 8 ] ]
```

<br>
<br>


## References

- [List-Extra.groupsOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupsOf)
- [_.chunk: lodash](https://lodash.com/docs/4.17.15#chunk)
- [iterable_chunk: PHP](https://www.php.net/manual/en/function.iterable-chunk.php)
- [array_chunk: PHP](https://www.php.net/manual/en/function.array-chunk.php)
- [str_split: PHP](https://www.php.net/manual/en/function.str-split.php)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)
- [even-chunks: @addaleax](https://www.npmjs.com/package/even-chunks)
- [chunk: @ryancole](https://www.npmjs.com/package/chunk)
- [iterable.chunk: @zhiyelee](https://www.npmjs.com/package/iterable.chunk)
- [chunk-iterable: @haio](https://www.npmjs.com/package/chunk-iterable)

[:running:]: https://npm.runkit.com/@extra-iterable/chunk
[:package:]: https://www.npmjs.com/package/@extra-iterable/chunk
[:moon:]: https://www.npmjs.com/package/@extra-iterable/chunk.min
[:ledger:]: https://unpkg.com/@extra-iterable/chunk/
[:vhs:]: https://asciinema.org/a/339723
