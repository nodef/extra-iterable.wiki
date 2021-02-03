Generate iterable from repeated function invocation.

> Alternatives: [from], [fromIterator], [fromRange], [fromInvocation], [fromApplication].<br>
> Similar: [toInvokable], [fromInvocation].

<br>

```javascript
function fromInvocation(fn, ...args)
// fn:   function (impure)
// args: arguments
```

```javascript
const xiterable = require('extra-iterable');

var x = xiterable.fromInvocation(Math.random);
[...xiterable.take(x, 4)];
// → [
//   0.9563611116619364,
//   0.9938159365212336,
//   0.38494305694810205,
//   0.06828624643528514
//]
```

<br>
<br>


## References

- [Math.random: MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random)


[from]: https://github.com/nodef/extra-iterable/wiki/from
[fromIterator]: https://github.com/nodef/extra-iterable/wiki/fromIterator
[fromRange]: https://github.com/nodef/extra-iterable/wiki/fromRange
[fromInvocation]: https://github.com/nodef/extra-iterable/wiki/fromInvocation
[fromApplication]: https://github.com/nodef/extra-iterable/wiki/fromApplication
[toInvokable]: https://github.com/nodef/extra-iterable/wiki/toInvokable
