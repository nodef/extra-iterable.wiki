Removes or replaces existing values. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
iterable.splice(x, [i], [n], ...vs);
// x:  an iterable
// i:  remove index (0)
// n:  number of values to remove (rest)
// vs: values to insert
// --> [removed, iterable]
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
iterable.splice(x, 2);
// [ [ 3, 4, 5 ], Iterable [ 1, 2 ] ]

iterable.splice(x, 2, 2);
// [ [ 3, 4 ], Iterable [ 1, 2, 5 ] ]

iterable.splice(x, 2, 2, 30, 40);
// [ [ 3, 4 ], Iterable [ 1, 2, 30, 40, 5 ] ]
```

### references

- [Array.prototype.splice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[:running:]: https://npm.runkit.com/@extra-iterable/splice
[:vhs:]: https://asciinema.org/a/vPn8oPjtVUoGcOZi4fYPI3Yfo
[:package:]: https://www.npmjs.com/package/@extra-iterable/splice
[:moon:]: https://www.npmjs.com/package/@extra-iterable/splice.min
