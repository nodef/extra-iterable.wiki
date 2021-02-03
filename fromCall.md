Generates iterable from function call. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [from], [fromRange], [fromCall], [fromApply].<br>
> Similar: [callable], [fromCall].

<br>

```javascript
iterable.fromCall(fc, ...as);
// fc: called function
// as: arguments
```

```javascript
const iterable = require("extra-iterable");

var x = iterable.fromCall(Math.random);
[...iterable.take(x, 4)];
// [
//   0.9563611116619364,
//   0.9938159365212336,
//   0.38494305694810205,
//   0.06828624643528514
// ]
```

<br>
<br>


## References

- [Math.random: MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random)

[:running:]: https://npm.runkit.com/@extra-iterable/from-call
[:package:]: https://www.npmjs.com/package/@extra-iterable/from-call
[:moon:]: https://www.npmjs.com/package/@extra-iterable/from-call.min
[:ledger:]: https://unpkg.com/@extra-iterable/from-call/
[:vhs:]: https://asciinema.org/a/345811
