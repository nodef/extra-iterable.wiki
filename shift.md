Removes first value.
> Alternatives: [default], [update].<br>
> Similar: [push], [pop], [shift], [unshift].

```javascript
array.shift(x);
// x: an array
// --> [value, array]
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.shift(x);
// [1, [2, 3]]

var x = [1, 2, 3, 4];
array.shift(x);
// [1, [2, 3, 4]]
```

### references

- [Array.prototype.shift(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)

[default]: https://github.com/nodef/extra-array/wiki/shift
[update]: https://github.com/nodef/extra-array/wiki/shift$
[push]: https://github.com/nodef/extra-array/wiki/push
[pop]: https://github.com/nodef/extra-array/wiki/pop
[shift]: https://github.com/nodef/extra-array/wiki/shift
[unshift]: https://github.com/nodef/extra-array/wiki/unshift
