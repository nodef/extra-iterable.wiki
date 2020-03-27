Fills with given value.
> Alternatives: [default], [update].

```javascript
array.fill$(x, v, [i], [I]);
// x: an array (updated)
// v: value
// i: start index (0)
// I: end index (end)
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.fill$(x, 2);
// [2, 2, 2, 2]

x;
// [2, 2, 2, 2]

var x = [1, 2, 3, 4];
array.fill$(x, 2, 1);
// [1, 2, 2, 2]

var x = [1, 2, 3, 4];
array.fill$(x, 2, 1, 3);
// [1, 2, 2, 4]
```

### references

- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)
- [Array.prototype.fill(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)

[default]: https://github.com/nodef/extra-array/wiki/fill
[update]: https://github.com/nodef/extra-array/wiki/fill$
