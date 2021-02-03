Fills with given value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [copy], [fill].

<br>

```javascript
iterable.fill(x, v, [i], [I]);
// x: an iterable
// v: value
// i: start index (0)
// I: end index (X)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
[...iterable.fill(x, 2)];
// [ 2, 2, 2, 2 ]

[...iterable.fill(x, 2, 1)];
// [ 1, 2, 2, 2 ]

[...iterable.fill(x, 2, 1, 3)];
// [ 1, 2, 2, 4 ]
```

<br>
<br>


## References

- [Array.prototype.fill: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:running:]: https://npm.runkit.com/@extra-iterable/fill
[:package:]: https://www.npmjs.com/package/@extra-iterable/fill
[:moon:]: https://www.npmjs.com/package/@extra-iterable/fill.min
[:ledger:]: https://unpkg.com/@extra-iterable/fill/
[copy]: https://github.com/nodef/extra-iterable/wiki/copy
[fill]: https://github.com/nodef/extra-iterable/wiki/fill
[:vhs:]: https://asciinema.org/a/339742
