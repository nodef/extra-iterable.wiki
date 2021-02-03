Flattens nested iterable, based on map function. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [flat], [flatMap].

<br>

```javascript
iterable.flatMap(x, [fm], [ft]);
// x:  a nested iterable
// fm: map function (v, i, x)
// ft: test function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

var x = [[1, 2], [3, [4, [5]]]];
[...iterable.flatMap(x)];
// [ 1, 2, 3, [ 4, [ 5 ] ] ]

[...iterable.flatMap(x, v => iterable.flat(v, 1))];
// [ 1, 2, 3, 4, [ 5 ] ]

[...iterable.flatMap(x, v => iterable.flat(v))];
// [ 1, 2, 3, 4, 5 ]
```

<br>
<br>


## References

- [Array.prototype.flatMap: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flatMap)
- [_.flatten: lodash](https://lodash.com/docs/#flatten)

[:running:]: https://npm.runkit.com/@extra-iterable/flat-map
[:package:]: https://www.npmjs.com/package/@extra-iterable/flat-map
[:moon:]: https://www.npmjs.com/package/@extra-iterable/flat-map.min
[:ledger:]: https://unpkg.com/@extra-iterable/flat-map/
[flat]: https://github.com/nodef/extra-iterable/wiki/flat
[flatMap]: https://github.com/nodef/extra-iterable/wiki/flatMap
[:vhs:]: https://asciinema.org/a/339749
