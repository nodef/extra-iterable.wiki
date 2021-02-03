Copies part of iterable within. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [copy], [copyWithin].<br>
> Similar: [copy], [fill].

<br>

```javascript
iterable.copyWithin(x, [j], [i], [I]);
// x: an iterable
// j: write index (0)
// i: read start index (0)
// I: read end index (X)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
[...iterable.copyWithin(x, 3)];
// [ 1, 2, 3, 1, 2 ]

[...iterable.copyWithin(x, 3, 1)];
// [ 1, 2, 3, 2, 3 ]

[...iterable.copyWithin(x, 3, 1, 2)];
// [ 1, 2, 3, 2, 5 ]
```

<br>
<br>


## References

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:running:]: https://npm.runkit.com/@extra-iterable/copy-within
[:package:]: https://www.npmjs.com/package/@extra-iterable/copy-within
[:moon:]: https://www.npmjs.com/package/@extra-iterable/copy-within.min
[:ledger:]: https://unpkg.com/@extra-iterable/copy-within/
[copy]: https://github.com/nodef/extra-iterable/wiki/copy
[copyWithin]: https://github.com/nodef/extra-iterable/wiki/copyWithin
[fill]: https://github.com/nodef/extra-iterable/wiki/fill
[:vhs:]: https://asciinema.org/a/339727
