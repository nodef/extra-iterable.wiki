Removes last value.
> Alternatives: [default], [update].<br>
> Similar: [push], [pop], [shift], [unshift].

```javascript
iterable.pop(x);
// x: an iterable
// --> [value, iterable]
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3];
iterable.pop(x);
// [3, [1, 2]]

var x = [1, 2, 3, 4];
iterable.pop(x);
// [4, [1, 2, 3]]
```

### references

- [iterable.prototype.pop(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/pop)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[default]: https://github.com/nodef/extra-iterable/wiki/pop
[update]: https://github.com/nodef/extra-iterable/wiki/pop$
[push]: https://github.com/nodef/extra-iterable/wiki/push
[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
