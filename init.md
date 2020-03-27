Gets values except last.
> Similar: [head], [tail], [init], [last].

```javascript
array.init(x);
// x: an array
```

```javascript
const array = require('extra-array');

array.init([1, 2, 3]);
// [1, 2]

array.init([1]);
// []
```

### references

- [Data.List.init(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:init)

[head]: https://github.com/nodef/extra-array/wiki/head
[tail]: https://github.com/nodef/extra-array/wiki/tail
[init]: https://github.com/nodef/extra-array/wiki/init
[last]: https://github.com/nodef/extra-array/wiki/last
