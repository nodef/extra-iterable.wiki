Gets value at fractional index.
> Alternatives: [one], [all], [fractional].

```javascript
array.getLerp(x, [n]);
// x: an array
// f: fractional index 0->1
// --> value
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.getLerp(x, 0.3);
// 4

array.getLerp(x, 0.9);
// 8
```

### references

- [lerp(): Processing](https://processing.org/reference/lerp_.html)
- [ArrayList.get(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))

[one]: https://github.com/nodef/extra-array/wiki/get
[all]: https://github.com/nodef/extra-array/wiki/getAll
[fractional]: https://github.com/nodef/extra-array/wiki/getLerp
