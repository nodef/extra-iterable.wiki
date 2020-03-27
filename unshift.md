Adds values to the start.
> Similar: [push], [pop], [shift], [unshift].

```javascript
iterable.unshift(x, ...vs);
// x:  an iterable
// vs: values to add
// --> iterable
```

```javascript
const iterable = require('extra-iterable');

var x = [3, 4];
[...iterable.unshift(x.values(), 2)];
// [ 2, 3, 4 ]

[...iterable.unshift(x.values(), 1, 2)];
// [ 1, 2, 3, 4 ]
```

### references

- [Array.prototype.unshift(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[push]: https://github.com/nodef/extra-iterable/wiki/push
[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
