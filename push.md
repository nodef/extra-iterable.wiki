Add values to the end.

> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
function push(x, ...vs)
// x:  an iterable
// vs: values to add
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2];
[...xiterable.push(x, 3)];
// → [1, 2, 3]

[...xiterable.push(x, 3, 4)];
// → [1, 2, 3, 4]
```

<br>
<br>


## References

- [Array.prototype.push: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
- [immutable-prototype: @azu](https://github.com/azu/immutable-prototype)


[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
[push]: https://github.com/nodef/extra-iterable/wiki/push
