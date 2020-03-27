Gets values except last.
> Similar: [head], [tail], [init], [last].

```javascript
iterable.init(x);
// x: an iterable
```

```javascript
const iterable = require('extra-iterable');

[...iterable.init([1, 2, 3])];
// [1, 2]

[...iterable.init([1])];
// []
```

### references

- [Data.List.init(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:init)

[head]: https://github.com/nodef/extra-iterable/wiki/head
[tail]: https://github.com/nodef/extra-iterable/wiki/tail
[init]: https://github.com/nodef/extra-iterable/wiki/init
[last]: https://github.com/nodef/extra-iterable/wiki/last
