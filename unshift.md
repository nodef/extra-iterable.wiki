Adds values to the start. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [push], [pop], [shift], [unshift].

<br>

```javascript
iterable.unshift(x, ...vs);
// x:  an iterable
// vs: values to add
```

```javascript
const iterable = require("extra-iterable");

var x = [3, 4];
[...iterable.unshift(x, 2)];
// [ 2, 3, 4 ]

[...iterable.unshift(x, 1, 2)];
// [ 1, 2, 3, 4 ]
```

<br>
<br>


## References

- [Array.prototype.unshift: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift)
- [array_unshift: PHP](https://www.php.net/manual/en/function.array-unshift.php)
- [Array.unshift: Ruby](https://ruby-doc.org/core-2.5.0/Array.html#method-i-unshift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[push]: https://github.com/nodef/extra-iterable/wiki/push
[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
[:running:]: https://npm.runkit.com/@extra-iterable/unshift
[:package:]: https://www.npmjs.com/package/@extra-iterable/unshift
[:moon:]: https://www.npmjs.com/package/@extra-iterable/unshift.min
[:ledger:]: https://unpkg.com/@extra-iterable/unshift/
[:vhs:]: https://asciinema.org/a/339841
