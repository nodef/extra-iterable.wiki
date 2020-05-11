Gets value at indices. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [one], [all].

```javascript
iterable.getAll(x, is);
// x:  an iterable
// is: indices (sorted)
// --> ...values
```

```javascript
const iterable = require('extra-iterable');

var x = [2, 4, 6, 8];
[...iterable.getAll(x, [1, 2])];
// [ 4, 6 ]

[...iterable.getAll(x, [1, 3])];
// [ 4, 8 ]
```

### references

- [iterableList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[one]: https://github.com/nodef/extra-iterable/wiki/get
[all]: https://github.com/nodef/extra-iterable/wiki/getAll
[:running:]: https://npm.runkit.com/@extra-iterable/get-all
[:package:]: https://www.npmjs.com/package/@extra-iterable/get-all
[:moon:]: https://www.npmjs.com/package/@extra-iterable/get-all.min
[:vhs:]: https://asciinema.org/a/328722
[:ledger:]: https://unpkg.com/@extra-iterable/get-all/
