Gets values except first.
> Similar: [head], [tail], [init], [last].

```javascript
iterable.tail(x);
// x: an iterable
```

```javascript
const iterable = require('extra-iterable');

[...iterable.tail([1, 2, 3])];
// [2, 3]

[...iterable.tail([1])];
// []
```

### references

- [Data.List.tail(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:tail)

[head]: https://github.com/nodef/extra-iterable/wiki/head
[tail]: https://github.com/nodef/extra-iterable/wiki/tail
[init]: https://github.com/nodef/extra-iterable/wiki/init
[last]: https://github.com/nodef/extra-iterable/wiki/last
