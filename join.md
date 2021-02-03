Join values together into a string.

> Similar: [concat], [join].

<br>

```javascript
function join(x, sep)
// x:   an iterable
// sep: separator [,]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2];
xiterable.join(x);
// → "1,2"

xiterable.join(x, " : ");
// → "1 : 2"
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)


[join]: https://github.com/nodef/extra-iterable/wiki/join
[concat]: https://github.com/nodef/extra-iterable/wiki/concat
