Removes last value. [:running:] [:vhs:] [:package:] [:moon:]
> Similar: [push], [pop], [shift], [unshift].

```javascript
iterable.pop(x);
// x: an iterable
// --> [value, iterable]
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
iterable.pop(x);
// [ 3, Iterable [ 1, 2 ] ]

var x = [1, 2, 3, 4];
iterable.pop(x);
// [ 4, Iterable [ 1, 2, 3 ] ]
```

### references

- [Array.prototype.push: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[push]: https://github.com/nodef/extra-iterable/wiki/push
[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
[:running:]: https://npm.runkit.com/@extra-iterable/pop
[:vhs:]: https://asciinema.org/a/TsVklG8h2RuGZYyAckLRA7vA3
[:package:]: https://www.npmjs.com/package/@extra-iterable/pop
[:moon:]: https://www.npmjs.com/package/@extra-iterable/pop.min
