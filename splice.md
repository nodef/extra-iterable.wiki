Removes or replaces existing values.
> Alternatives: [default], [update].

```javascript
iterable.splice(x, i, [n], ...vs);
// x:  an iterable
// i:  remove index
// n:  no. of values to remove
// vs: values to insert
// --> [removed, iterable]
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
iterable.splice(x, 2);
// [ [ 3, 4, 5 ], [ 1, 2 ] ]

iterable.splice(x, 2, 2);
// [ [ 3, 4 ], [ 1, 2, 5 ] ]

iterable.splice(x, 2, 2, 30, 40);
// [ [ 3, 4 ], [ 1, 2, 30, 40, 5 ] ]
```

### references

- [iterable.prototype.splice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/splice)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[default]: https://github.com/nodef/extra-iterable/wiki/splice
[update]: https://github.com/nodef/extra-iterable/wiki/splice$
