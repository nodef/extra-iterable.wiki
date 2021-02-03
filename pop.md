Removes last value.

> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
xiterable.pop(x);
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
xiterable.pop(x);
// → [1, 2]

var x = [1, 2, 3, 4];
xiterable.pop(x);
// → [1, 2, 3]
```

<br>
<br>


## References

- [Array.prototype.pop: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop)
- [immutable-prototype: @azu](https://github.com/azu/immutable-prototype)
