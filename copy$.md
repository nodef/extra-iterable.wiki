Copies part of array to another.
> Alternatives: [default], [update].<br>
> Similar: [within], [another].

```javascript
array.copy$(x, y, [j], [i], [I]);
// x: target array (updated)
// y: source array
// j: write index (0)
// i: read start index (0)
// I: read end index (x.length)
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
var y = [10, 20, 30];
array.copy$(x, y);
// [10, 20, 30, 4, 5]

x;
// [10, 20, 30, 4, 5]

var x = [1, 2, 3, 4, 5];
array.copy$(x, y, 1);
// [1, 10, 20, 30, 5]

var x = [1, 2, 3, 4, 5];
array.copy$(x, y, 1, 1);
// [1, 20, 30, 4, 5]

var x = [1, 2, 3, 4, 5];
array.copy$(x, y, 1, 1, 2);
// [1, 20, 3, 4, 5]
```

### references

- [Collections.copy(): Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#copy(java.util.List,%20java.util.List))
- [Array.prototype.copyWithin(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)

[default]: https://github.com/nodef/extra-array/wiki/copy
[update]: https://github.com/nodef/extra-array/wiki/copy$
[within]: https://github.com/nodef/extra-array/wiki/copyWithin
[another]: https://github.com/nodef/extra-array/wiki/copy
