Appends values from iterables. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [concat], [join].

<br>

```javascript
iterable.concat(...xs);
// xs: iterables
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2];
var y = [3, 4];
[...iterable.concat(x, y)];
// [ 1, 2, 3, 4 ]

[...iterable.concat(x, y, y)];
// [ 1, 2, 3, 4, 3, 4 ]
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)

[:running:]: https://npm.runkit.com/@extra-iterable/concat
[:package:]: https://www.npmjs.com/package/@extra-iterable/concat
[:moon:]: https://www.npmjs.com/package/@extra-iterable/concat.min
[:ledger:]: https://unpkg.com/@extra-iterable/concat/
[concat]: https://github.com/nodef/extra-iterable/wiki/concat
[join]: https://github.com/nodef/extra-iterable/wiki/join
[:vhs:]: https://asciinema.org/a/339725
