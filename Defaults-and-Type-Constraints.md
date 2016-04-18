
At first we [compare][benchmark-options] a no-opts initializer with those with default values and time constraints:

```
             no opts:   1186020.0 i/s
        with 2 types:    744825.4 i/s - 1.59x slower
     with 2 defaults:    644170.0 i/s - 1.84x slower
with defaults and types: 534200.0 i/s - 2.22x slower
```

Defaults are slow. The more defaults you add the slower the instantiation.

Let's [add more details][benchmark_several_defaults]:

```
        without defaults:   3412165.6 i/s
with 0 of 1 default used:   1816946.6 i/s - 1.88x slower
with 0 of 2 defaults used:  1620908.5 i/s - 2.11x slower
with 0 of 3 defaults used:  1493410.6 i/s - 2.28x slower
with 1 of 1 default used:    797438.8 i/s - 4.28x slower
with 1 of 2 defaults used:   754533.4 i/s - 4.52x slower
with 1 of 3 defaults used:   716828.9 i/s - 4.76x slower
with 2 of 2 defaults used:   622569.8 i/s - 5.48x slower
with 2 of 3 defaults used:   604062.1 i/s - 5.65x slower
with 3 of 3 defaults used:   533233.4 i/s - 6.40x slower
```

A single declaration of default values costs about 90% additional time. Its usage costs full 300%, and every next default adds 80% more.

Avoid defaults when possible!

[benchmark-options]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/options.rb
[benchmark_several_defaults]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/several_defaults.rb
