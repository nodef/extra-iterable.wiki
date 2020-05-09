Removes first value. [:running:] [:vhs:] [:package:] [:moon:]
> Similar: [push], [pop], [shift], [unshift].

```javascript
iterable.shift(x);
// x: an iterable
// --> [value, iterator]
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
iterable.shift(x);
// [1, Iterable [2, 3]]

var x = [1, 2, 3, 4];
iterable.shift(x);
// [1, Iterable [2, 3, 4]]
```

### references

- [Array.prototype.shift(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[push]: https://github.com/nodef/extra-iterable/wiki/push
[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
[:running:]: https://npm.runkit.com/@extra-iterable/shift
[:vhs:]: https://asciinema.org/a/Y2Bd7PmNd8eSAdbEVOLQFriCV
[:package:]: https://www.npmjs.com/package/@extra-iterable/shift
[:moon:]: https://www.npmjs.com/package/@extra-iterable/shift.min
