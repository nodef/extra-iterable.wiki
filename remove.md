Removes value at index. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Similar: [get], [set], [remove].

```javascript
iterable.remove(x, i);
// x: an iterable
// i: index
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.splice(x, 2)];
// [ 1, 2 ]

[...iterable.splice(x, 2, 2)];
// [ 1, 2, 5 ]

[...iterable.splice(x, 2, 2, 30, 40)];
// [ 1, 2, 30, 40, 5 ]
```

### references

- [Array.prototype.splice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:vhs:]: https://asciinema.org/a/332003
[:running:]: https://npm.runkit.com/@extra-iterable/remove
[:package:]: https://www.npmjs.com/package/@extra-iterable/remove
[:moon:]: https://www.npmjs.com/package/@extra-iterable/remove.min
[:ledger:]: https://unpkg.com/@extra-iterable/remove/
[get]: https://github.com/nodef/extra-iterable/wiki/get
[set]: https://github.com/nodef/extra-iterable/wiki/set
[remove]: https://github.com/nodef/extra-iterable/wiki/remove
