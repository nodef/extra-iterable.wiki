Gets value at indices.
> Alternatives: [one], [all], [fractional].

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
// [4, 6]

[...iterable.getAll(x, [1, 3])];
// [4, 8]
```

### references

- [iterableList.get(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[one]: https://github.com/nodef/extra-iterable/wiki/get
[all]: https://github.com/nodef/extra-iterable/wiki/getAll
[fractional]: https://github.com/nodef/extra-iterable/wiki/getLerp
