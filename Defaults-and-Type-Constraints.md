
At first we [compare][benchmark-options] a no-opts initializer with those with default values and time constraints:

```
             no opts:    726484.8 i/s
       with defaults:    633811.3 i/s - 1.15x  slower
          with types:    589232.1 i/s - 1.23x  slower
with defaults and types: 497614.9 i/s - 1.46x  slower
```

Defaults are slow. The more defaults you add the slower the instantiation.

Let's [add more details][benchmark_several_defaults]:

```
without defaults:           2216889.1 i/s
with 0 of 1 default  used:  1918463.5 i/s - 1.16x  slower
with 0 of 2 defaults used:  1714128.0 i/s - 1.29x  slower
with 0 of 3 defaults used:  1585061.5 i/s - 1.40x  slower
with 1 of 1 default  used:   802490.9 i/s - 2.76x  slower
with 1 of 2 defaults used:   767560.0 i/s - 2.89x  slower
with 1 of 3 defaults used:   731187.0 i/s - 3.03x  slower
with 2 of 2 defaults used:   601443.1 i/s - 3.69x  slower
with 2 of 3 defaults used:   575309.9 i/s - 3.85x  slower
with 3 of 3 defaults used:   528110.4 i/s - 4.20x  slower
```

Defaults are so slow because we have to use `instance_eval` for default value assignment.

You'd better reload the initializer instead of using `:default` option when this kind of slowness becomes critical.

[benchmark-options]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/options.rb
[benchmark_several_defaults]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/several_defaults.rb
