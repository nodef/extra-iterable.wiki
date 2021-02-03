Check if an iterable is empty.

> Similar: [index], [indexRange], [size], [isEmpty].

<br>

```javascript
function isEmpty(x)
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
xiterable.isEmpty(x);
// → false

var x = [];
xiterable.isEmpty(x);
// → true
```

<br>
<br>


## References

- [Data.List.null: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:null)
- [List.isEmpty: elm](https://package.elm-lang.org/packages/elm/core/latest/List#isEmpty)
- [Array.length: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length)


[size]: https://github.com/nodef/extra-iterable/wiki/size
[index]: https://github.com/nodef/extra-iterable/wiki/index
[indexRange]: https://github.com/nodef/extra-iterable/wiki/indexRange
[isEmpty]: https://github.com/nodef/extra-iterable/wiki/isEmpty
