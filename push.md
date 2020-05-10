Adds values to the end. [:running:] [:vhs:] [:package:] [:moon:]
> Similar: [push], [pop], [shift], [unshift].

```javascript
iterable.push(x, ...vs);
// x:  an iterable
// vs: values to add
// --> iterable
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2];
[...iterable.push(x, 3)];
// [ 1, 2, 3 ]

[...iterable.push(x, 3, 4)];
// [ 1, 2, 3, 4 ]
```

### references

- [Array.prototype.push: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[push]: https://github.com/nodef/extra-iterable/wiki/push
[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
[:running:]: https://npm.runkit.com/@extra-iterable/push
[:vhs:]: https://asciinema.org/a/VxC0u6dbysDMkl6gJS0B597qd
[:package:]: https://www.npmjs.com/package/@extra-iterable/push
[:moon:]: https://www.npmjs.com/package/@extra-iterable/push.min
