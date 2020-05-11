Counts occurrences of values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [one], [all].

```javascript
iterable.countOn(x, [fn], [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
// --> Map {value => count}
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 1, 2, 2, 4];
iterable.countOn(x);
// Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = [1, 2, 3, 4];
iterable.countOn(x, v => v % 2);
// Map(2) { 1 => 2, 0 => 2 }
```

### references

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)

[one]: https://github.com/nodef/extra-iterable/wiki/count
[all]: https://github.com/nodef/extra-iterable/wiki/countOn
[:running:]: https://npm.runkit.com/@extra-iterable/count-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/count-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/count-on.min
[:vhs:]: https://asciinema.org/a/328703
[:ledger:]: https://unpkg.com/@extra-iterable/count-on/
