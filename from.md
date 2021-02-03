Converts iterator to iterable. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [from], [fromRange], [fromCall], [fromApply].<br>
> Similar: [isIterator], [iterator], [from].

<br>

```javascript
iterable.from(x);
// x: an iterator/iterable
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2].values();
var xi = x[Symbol.iterator]();
[...iterable.from(xi)];
// [ 1, 2 ]
```

<br>
<br>


## References

- [Symbol.iterator: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator)

[:running:]: https://npm.runkit.com/@extra-iterable/from
[:package:]: https://www.npmjs.com/package/@extra-iterable/from
[:moon:]: https://www.npmjs.com/package/@extra-iterable/from.min
[:ledger:]: https://unpkg.com/@extra-iterable/from/
[from]: https://github.com/nodef/extra-iterable/wiki/from
[iterator]: https://github.com/nodef/extra-iterable/wiki/iterator
[isIterator]: https://github.com/nodef/extra-iterable/wiki/isIterator
[fromRange]: https://github.com/nodef/extra-iterable/wiki/fromRange
[fromApply]: https://github.com/nodef/extra-iterable/wiki/fromApply
[:vhs:]: https://asciinema.org/a/340078
