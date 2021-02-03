Removes first value.

> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
xiterable.shift(x);
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
[...xiterable.shift(x)];
// → [2, 3]

var x = [1, 2, 3, 4];
[...xiterable.shift(x)];
// → [2, 3, 4]
```

<br>
<br>


## References

- [Array.prototype.shift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
- [immutable-prototype: @azu](https://github.com/azu/immutable-prototype)
