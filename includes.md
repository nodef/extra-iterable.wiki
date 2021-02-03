Check if iterable has a value.

> Similar: [search], [indexOf], [hasValue], [includes].

<br>

```javascript
function includes(x, v, i)
// x: an iterable
// v: search value
// i: start index [0]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, -3];
xiterable.includes(x, 3);
// → false

xiterable.includes(x, -3);
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)


[indexOf]: https://github.com/nodef/extra-iterable/wiki/indexOf
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[includes]: https://github.com/nodef/extra-iterable/wiki/includes
[search]: https://github.com/nodef/extra-iterable/wiki/search
