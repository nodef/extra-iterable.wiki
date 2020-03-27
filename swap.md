Exchanges two values.
> Alternatives: [default], [update].

```javascript
iterable.swap(x, i, j);
// x: an iterable
// i: an index
// j: another index
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.swap(x, 0, 1);
// [2, 1, 3, 4]

iterable.swap(x, 0, -1);
// [4, 2, 3, 1]

iterable.swap(x, 0, 0);
// [1, 2, 3, 4]
```

### references

- [Collections.swap(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap: @alferov](https://www.npmjs.com/package/pure-swap)
- [List-Extra.swapAt(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)

[default]: https://github.com/nodef/extra-iterable/wiki/swap
[update]: https://github.com/nodef/extra-iterable/wiki/swap$
