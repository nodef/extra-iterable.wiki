Gets value at index (+ve, -ve).
> Alternatives: [one], [all], [fractional].

```javascript
iterable.get(x, i);
// x: an iterable
// i: index (-ve: from right)
// --> value
```

```javascript
const iterable = require('extra-iterable');

var x = [2, 4, 6, 8];
iterable.get(x, 1);
// 4

iterable.get(x, -1);
// 8
```

### references

- [iterableList.get(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/iterableList.html#get(int))

[one]: https://github.com/nodef/extra-iterable/wiki/get
[all]: https://github.com/nodef/extra-iterable/wiki/getAll
[fractional]: https://github.com/nodef/extra-iterable/wiki/getLerp
