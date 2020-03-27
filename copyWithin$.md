Copies part of array within.
> Alternatives: [default], [update].<br>
> Similar: [within], [another].

```javascript
array.copyWithin$(x, j, [i], [I]);
// x: an array (updated)
// j: write index
// i: read start index (0)
// I: read end index   (x.length)
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.copyWithin$(x, 3);
// [1, 2, 3, 1, 2]

x;
// [1, 2, 3, 1, 2]

var x = [1, 2, 3, 4, 5];
array.copyWithin$(x, 3, 1);
// [1, 2, 3, 2, 3]

var x = [1, 2, 3, 4, 5];
array.copyWithin$(x, 3, 1, 2);
// [1, 2, 3, 2, 5]
```

### references

- [Array.prototype.copyWithin(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)

[default]: https://github.com/nodef/extra-array/wiki/copyWithin
[update]: https://github.com/nodef/extra-array/wiki/copyWithin$
[within]: https://github.com/nodef/extra-array/wiki/copyWithin
[another]: https://github.com/nodef/extra-array/wiki/copy
