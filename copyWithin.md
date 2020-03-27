Copies part of iterable within.
> Alternatives: [default], [update].<br>
> Similar: [within], [another].

```javascript
iterable.copyWithin(x, j, [i], [I]);
// x: an iterable
// j: write index
// i: read start index (0)
// I: read end index   (x.length)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
iterable.copyWithin(x, 3);
// [1, 2, 3, 1, 2]

iterable.copyWithin(x, 3, 1);
// [1, 2, 3, 2, 3]

iterable.copyWithin(x, 3, 1, 2);
// [1, 2, 3, 2, 5]
```

### references

- [iterable.prototype.copyWithin(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/copyWithin)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[default]: https://github.com/nodef/extra-iterable/wiki/copyWithin
[update]: https://github.com/nodef/extra-iterable/wiki/copyWithin$
[within]: https://github.com/nodef/extra-iterable/wiki/copyWithin
[another]: https://github.com/nodef/extra-iterable/wiki/copy
