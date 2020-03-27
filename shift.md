Removes first value.
> Alternatives: [default], [update].<br>
> Similar: [push], [pop], [shift], [unshift].

```javascript
iterable.shift(x);
// x: an iterable
// --> [value, iterable]
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
iterable.shift(x);
// [1, [2, 3]]

var x = [1, 2, 3, 4];
iterable.shift(x);
// [1, [2, 3, 4]]
```

### references

- [iterable.prototype.shift(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/shift)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[default]: https://github.com/nodef/extra-iterable/wiki/shift
[update]: https://github.com/nodef/extra-iterable/wiki/shift$
[push]: https://github.com/nodef/extra-iterable/wiki/push
[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
