Gets value at indices (+ve, -ve).
> Alternatives: [one], [all], [fractional].

```javascript
array.getAll(x, is);
// x:  an array
// is: indices (-ve: from right)
// --> [...values]
```

```javascript
const array = require('extra-array');

var x = [2, 4, 6, 8];
array.getAll(x, [1, 2]);
// [4, 6]

array.getAll(x, [-1, -2]);
// [8, 6]
```

### references

- [ArrayList.get(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))

[one]: https://github.com/nodef/extra-array/wiki/get
[all]: https://github.com/nodef/extra-array/wiki/getAll
[fractional]: https://github.com/nodef/extra-array/wiki/getLerp
