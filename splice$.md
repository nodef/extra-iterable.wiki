Removes or replaces existing values.
> Alternatives: [default], [update].

```javascript
array.splice$(x, i, [n], ...vs);
// x:  an array
// i:  remove index
// n:  no. of values to remove
// vs: values to insert
// --> removed
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.splice$(x, 2);
// [ 3, 4, 5 ]

x;
// [ 1, 2 ]

var x = [1, 2, 3, 4, 5];
array.splice$(x, 2, 2);
// [ 3, 4 ]   (x = [ 1, 2, 5 ])

var x = [1, 2, 3, 4, 5];
array.splice$(x, 2, 2, 30, 40);
// [ 3, 4 ]   (x = [ 1, 2, 30, 40, 5 ])
```

### references

- [Array.prototype.splice(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)

[default]: https://github.com/nodef/extra-array/wiki/splice
[update]: https://github.com/nodef/extra-array/wiki/splice$
