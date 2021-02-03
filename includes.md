Checks if iterable has a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [search], [indexOf], [hasValue], [includes].

<br>

```javascript
iterable.includes(x, v, [i]);
// x: an iterable
// v: search value
// i: start index (0)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, -3];
iterable.includes(x, 3);
// false

iterable.includes(x, -3);
// true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)

[:running:]: https://npm.runkit.com/@extra-iterable/includes
[:package:]: https://www.npmjs.com/package/@extra-iterable/includes
[:moon:]: https://www.npmjs.com/package/@extra-iterable/includes.min
[:ledger:]: https://unpkg.com/@extra-iterable/includes/
[search]: https://github.com/nodef/extra-iterable/wiki/search
[indexOf]: https://github.com/nodef/extra-iterable/wiki/indexOf
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[includes]: https://github.com/nodef/extra-iterable/wiki/includes
[:vhs:]: https://asciinema.org/a/339758
