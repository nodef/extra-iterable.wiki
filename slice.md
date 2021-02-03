Gets part of an iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
iterable.slice(x, [i], [I]);
// x: an iterable
// i: start index (-ve: from right) (0)
// I: end index (-ve: from right) (X)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
[...iterable.slice(x, 2)];
// [ 3, 4, 5 ]

[...iterable.slice(x, 2, 4)];
// [ 3, 4 ]

[...iterable.slice(x, -3, -1)];
// [ 3, 4 ]
```

<br>
<br>


## References

- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)

[:running:]: https://npm.runkit.com/@extra-iterable/slice
[:package:]: https://www.npmjs.com/package/@extra-iterable/slice
[:moon:]: https://www.npmjs.com/package/@extra-iterable/slice.min
[:ledger:]: https://unpkg.com/@extra-iterable/slice/
[:vhs:]: https://asciinema.org/a/339826
