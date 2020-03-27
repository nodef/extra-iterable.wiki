Gets value at fractional index.
> Alternatives: [one], [all], [fractional].

```javascript
iterable.getLerp(x, [n]);
// x: an iterable
// f: fractional index 0->1
// --> value
```

```javascript
const iterable = require('extra-iterable');

var x = [2, 4, 6, 8];
iterable.getLerp(x, 0.3);
// 4

iterable.getLerp(x, 0.9);
// 8
```

### references

- [lerp(): Processing](https://processing.org/reference/lerp_.html)
- [iterableList.get(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[one]: https://github.com/nodef/extra-iterable/wiki/get
[all]: https://github.com/nodef/extra-iterable/wiki/getAll
[fractional]: https://github.com/nodef/extra-iterable/wiki/getLerp
