Add values to the start.

> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
function unshift(x, ...vs)
// x:  an iterable
// vs: values to add
```

```javascript
const xiterable = require('extra-iterable');

var x = [3, 4];
[...xiterable.unshift(x, 2)];
// → [2, 3, 4]

[...xiterable.unshift(x, 1, 2)];
// → [1, 2, 3, 4]
```

<br>
<br>


## References

- [Array.prototype.unshift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift)
- [array_unshift: PHP](https://www.php.net/manual/en/function.array-unshift.php)
- [Array.unshift: Ruby](https://ruby-doc.org/core-2.5.0/Array.html#method-i-unshift)
- [immutable-prototype: @azu](https://github.com/azu/immutable-prototype)


[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
[push]: https://github.com/nodef/extra-iterable/wiki/push
