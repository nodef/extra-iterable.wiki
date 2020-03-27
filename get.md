Gets value at index (+ve, -ve).
> Alternatives: [one], [all], [fractional].

```javascript
array.get(x, i);
// x: an array
// i: index (-ve: from right)
// --> value
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.get(x, 1);
// 4

array.get(x, -1);
// 8
```

### references

- [ArrayList.get(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))

[one]: https://github.com/nodef/extra-array/wiki/get
[all]: https://github.com/nodef/extra-array/wiki/getAll
[fractional]: https://github.com/nodef/extra-array/wiki/getLerp
