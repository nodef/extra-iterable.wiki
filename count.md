Counts values which satisfy a test.
> Alternatives: [one], [all].

```javascript
array.count(x, v, [fn]);
// x:   an array
// fn:  test function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 1, 2, 2, 4];
array.count(x, v => v % 2 === 0);
// 3
```

### references

- [count-array-values: @zeke](https://www.npmjs.com/package/count-array-values)
- [_.countBy(): lodash](https://lodash.com/docs/4.17.15#countBy)
- [List-Extra.count(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)

[one]: https://github.com/nodef/extra-array/wiki/count
[all]: https://github.com/nodef/extra-array/wiki/countOn
