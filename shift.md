Removes first value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
iterable.shift(x);
// x: an iterable
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3];
[...iterable.shift(x)];
// [ 2, 3 ]

var x = [1, 2, 3, 4];
[...iterable.shift(x)];
// [ 2, 3, 4 ]
```

<br>
<br>


## References

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[push]: https://github.com/nodef/extra-iterable/wiki/push
[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
[:running:]: https://npm.runkit.com/@extra-iterable/shift
[:package:]: https://www.npmjs.com/package/@extra-iterable/shift
[:moon:]: https://www.npmjs.com/package/@extra-iterable/shift.min
[:ledger:]: https://unpkg.com/@extra-iterable/shift/
[:vhs:]: https://asciinema.org/a/339824
