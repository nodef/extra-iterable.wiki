Adds values to the end. 
> Alternatives: [default], [update].<br>
> Similar: [push], [pop], [shift], [unshift].

```javascript
iterable.push(x, ...vs);
// x:  an iterable
// vs: values to add
// --> iterable
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2];
iterable.push(x, 3);
// [1, 2, 3]

iterable.push(x, 3, 4);
// [1, 2, 3, 4]
```

### references

- [iterable.prototype.push(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/push)
- [immutable-iterable-prototype: @azu](https://github.com/azu/immutable-iterable-prototype)

[default]: https://github.com/nodef/extra-iterable/wiki/push
[update]: https://github.com/nodef/extra-iterable/wiki/push$
[push]: https://github.com/nodef/extra-iterable/wiki/push
[pop]: https://github.com/nodef/extra-iterable/wiki/pop
[shift]: https://github.com/nodef/extra-iterable/wiki/shift
[unshift]: https://github.com/nodef/extra-iterable/wiki/unshift
