Remove value at index.

> Similar: [get], [set], [remove].

<br>

```javascript
function remove(x, i)
// x: an iterable
// i: index
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.remove(x, 2)];
// → [1, 2, 4, 5]
```

<br>
<br>


## References

- [Array.prototype.splice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-prototype: @azu](https://github.com/azu/immutable-prototype)


[set]: https://github.com/nodef/extra-iterable/wiki/set
[remove]: https://github.com/nodef/extra-iterable/wiki/remove
[get]: https://github.com/nodef/extra-iterable/wiki/get
