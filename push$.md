Adds values to the end. 
> Alternatives: [default], [update].<br>
> Similar: [push], [pop], [shift], [unshift].

```javascript
array.push$(x, ...vs);
// x:  an array (updated)
// vs: values to add
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2];
array.push$(x, 3);
// [1, 2, 3]

x;
// [1, 2, 3]

var x = [1, 2];
array.push$(x, 3, 4);
// [1, 2, 3, 4]
```

### references

- [Array.prototype.push(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
- [immutable-array-prototype: @azu](https://github.com/azu/immutable-array-prototype)

[default]: https://github.com/nodef/extra-array/wiki/push
[update]: https://github.com/nodef/extra-array/wiki/push$
[push]: https://github.com/nodef/extra-array/wiki/push
[pop]: https://github.com/nodef/extra-array/wiki/pop
[shift]: https://github.com/nodef/extra-array/wiki/shift
[unshift]: https://github.com/nodef/extra-array/wiki/unshift
