Joins values together. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [concat], [join].

<br>

```javascript
iterable.join(x, [sep]);
// x:   an iterable
// sep: separator (,)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2];
iterable.join(x);
// "1,2"

iterable.join(x, " : ");
// "1 : 2"
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)

[:running:]: https://npm.runkit.com/@extra-iterable/join
[:package:]: https://www.npmjs.com/package/@extra-iterable/join
[:moon:]: https://www.npmjs.com/package/@extra-iterable/join.min
[:ledger:]: https://unpkg.com/@extra-iterable/join/
[concat]: https://github.com/nodef/extra-iterable/wiki/concat
[join]: https://github.com/nodef/extra-iterable/wiki/join
[:vhs:]: https://asciinema.org/a/339783
