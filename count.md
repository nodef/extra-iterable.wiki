Count values which satisfy a test.

> Alternatives: [count], [countAs].<br>
> Similar: [count], [partition].

<br>

```javascript
function count(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 1, 2, 2, 4];
xiterable.count(x, v => v % 2 === 1);
// → 2

xiterable.count(x, v => v % 2 === 0);
// → 3
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-values: @zeke](https://www.npmjs.com/package/count-values)


[countAs]: https://github.com/nodef/extra-iterable/wiki/countAs
[partition]: https://github.com/nodef/extra-iterable/wiki/partition
[count]: https://github.com/nodef/extra-iterable/wiki/count
