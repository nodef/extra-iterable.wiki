Fills with given value.
> Alternatives: [default], [update].

```javascript
iterable.fill(x, v, [i], [I]);
// x: an iterable
// v: value
// i: start index (0)
// I: end index (end)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.fill(x, 2);
// [2, 2, 2, 2]

iterable.fill(x, 2, 1);
// [1, 2, 2, 2]

iterable.fill(x, 2, 1, 3);
// [1, 2, 2, 4]
```

### references

- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)
- [iterable.prototype.fill(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/fill)

[default]: https://github.com/nodef/extra-iterable/wiki/fill
[update]: https://github.com/nodef/extra-iterable/wiki/fill$
