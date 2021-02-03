Checks if there are no duplicate values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [unique], [isUnique].<br>
> Similar: [isUnique], [isDisjoint], [intersection].

<br>

```javascript
iterable.isUnique(x, [fc], [fm]);
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```
> :stopwatch: Compare function => O(n²).

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, -1, -2];
iterable.isUnique(x);
// true

iterable.isUnique(x, (a, b) => Math.abs(a) - Math.abs(b));
// false

iterable.isUnique(x, null, v => Math.abs(v));
// false
```

<br>
<br>


## References

- [Data.List.Unique.isUnique: Haskell](https://hackage.haskell.org/package/Unique-0.4.7.7/docs/Data-List-Unique.html#v:isUnique)
- [List-Extra.allDifferent: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferent)
- [List-Extra.allDifferentBy: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#allDifferentBy)
- [is-iterable-uniq: @Richienb](https://www.npmjs.com/package/is-iterable-uniq)

[:running:]: https://npm.runkit.com/@extra-iterable/is-unique
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-unique
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-unique.min
[:ledger:]: https://unpkg.com/@extra-iterable/is-unique/
[unique]: https://github.com/nodef/extra-iterable/wiki/unique
[isUnique]: https://github.com/nodef/extra-iterable/wiki/isUnique
[isDisjoint]: https://github.com/nodef/extra-iterable/wiki/isDisjoint
[intersection]: https://github.com/nodef/extra-iterable/wiki/intersection
[:vhs:]: https://asciinema.org/a/339780
