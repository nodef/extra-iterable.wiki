Flattens nested iterable to given depth. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [flat], [flatMap].

<br>

```javascript
iterable.flat(x, [n], [fm], [ft]);
// x:  a nested iterable
// n:  maximum depth (-1 => all)
// fm: map function (v, i, x)
// ft: test function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

var x = [[1, 2], [3, [4, [5]]]];
[...iterable.flat(x)];
// [ 1, 2, 3, 4, 5 ]

[...iterable.flat(x, 1)];
// [ 1, 2, 3, [ 4, [ 5 ] ] ]

[...iterable.flat(x, 2)];
// [ 1, 2, 3, 4, [ 5 ] ]
```

<br>
<br>


## References

- [Array.prototype.flat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)

[:running:]: https://npm.runkit.com/@extra-iterable/flat
[:package:]: https://www.npmjs.com/package/@extra-iterable/flat
[:moon:]: https://www.npmjs.com/package/@extra-iterable/flat.min
[:ledger:]: https://unpkg.com/@extra-iterable/flat/
[flat]: https://github.com/nodef/extra-iterable/wiki/flat
[flatMap]: https://github.com/nodef/extra-iterable/wiki/flatMap
[:vhs:]: https://asciinema.org/a/339748
