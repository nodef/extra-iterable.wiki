Removes or replaces existing values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

<br>

```javascript
iterable.splice(x, [i], [n], ...vs);
// x:  an iterable
// i:  remove index (0)
// n:  number of values to remove (rest)
// vs: values to insert
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
[...iterable.splice(x, 2)];
// [ 1, 2 ]

[...iterable.splice(x, 2, 2)];
// [ 1, 2, 5 ]

[...iterable.splice(x, 2, 2, 30, 40)];
// [ 1, 2, 30, 40, 5 ]
```

<br>
<br>


## References

- [Array.prototype.splice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:running:]: https://npm.runkit.com/@extra-iterable/splice
[:package:]: https://www.npmjs.com/package/@extra-iterable/splice
[:moon:]: https://www.npmjs.com/package/@extra-iterable/splice.min
[:ledger:]: https://unpkg.com/@extra-iterable/splice/
[:vhs:]: https://asciinema.org/a/339829
