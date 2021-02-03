Generate a function that iterates over values upon invocation.

> Similar: [toInvokable], [fromInvocation].

<br>

```javascript
function toInvokable(x)
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
var f = xiterable.toInvokable(x);

xiterable.for(var i=0; i<8; i++)
  console.xiterable.log(xiterable.f());
// → 1
// → 2
// → 3
// → 4
// → undefined
// → undefined
// → undefined
// → undefined
```

<br>
<br>


## References

- [Math.random: MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random)


[toInvokable]: https://github.com/nodef/extra-iterable/wiki/toInvokable
[fromInvocation]: https://github.com/nodef/extra-iterable/wiki/fromInvocation
