Below we compared initializers provided by gems from the [post 'Con-Struct Attibutes' by Jan Lelis][con-struct]:

* [active_attr][active_attr]
* [anima][anima]
* [attr_extras][attr_extras]
* [concord][concord]
* [fast_attr][fast_attr]
* [kwattr][kwattr]
* [value_struct][value_struct]
* [values][values]
* [virtus][virtus]

[con-struct]: http://idiosyncratic-ruby.com/18-con-struct-attributes.html
[active_attr]: https://github.com/cgriego/active_attr
[anima]: https://github.com/mbj/anima
[attr_extras]: https://github.com/barsoom/attr_extras
[concord]: https://github.com/mbj/concord
[fast_attr]: https://github.com/applift/fast_attributes
[kwattr]: https://github.com/etiennebarrie/kwattr
[value_struct]: https://github.com/janlelis/value_struct
[values]: https://github.com/tcrayford/values
[virtus]: https://github.com/solnic/virtus

Because the gems has their restrictions, in benchmarks we tested only comparable examples.
A corresponding code in plain Ruby was taken for comparison.

### Without Options

Results for [the examples][benchmark_without_options]

Benchmark for instantiation of plain arguments (params):

```
        value_struct:  4179441.8 i/s
         Core Struct:  4177375.0 i/s - same-ish: difference falls within error
          plain Ruby:  3973097.1 i/s - 1.05x  slower
     dry-initializer:  2470507.5 i/s - 1.69x  slower
             concord:  1305579.7 i/s - 3.20x  slower
              values:   582277.0 i/s - 7.18x  slower
         attr_extras:   524370.9 i/s - 7.97x  slower
```

Version v0.12.0 (as well as 1.0.0) becomes 40% slower because of new features like the following:

```ruby
class Foo
  extend Dry::Initializer::Mixin

  param  :name
  option :name
  option :'first name', as: :name
end

Foo.new('Andy').name               # => 'Andy'
Foo.new(name: 'Andy').name         # => 'Andy'
Foo.new('first name': 'Andy').name # => 'Andy' (notice the source key cannot be used as a variable name!)
```

### With Default Values

Results for [the examples][benchmark_with_defaults]

```
          plain Ruby:  3363360.8 i/s
     dry-initializer:   589707.7 i/s - 5.70x  slower
              kwattr:   581279.6 i/s - 5.79x  slower
         active_attr:   296084.0 i/s - 11.36x  slower
```

### With Type Constraints

Results for [the examples][benchmark_with_types]

```
          plain Ruby:  1005285.5 i/s
     dry-initializer:   650681.4 i/s - 1.54x  slower
     fast_attributes:   549829.7 i/s - 1.83x  slower
              virtus:   134335.2 i/s - 7.48x  slower
```

To recap, `dry-initializer` is still a fastest DSL for rubies 2.2+.
Possibly you shouldn't need it in cases when core `Struct` is sufficient.

[benchmark_without_options]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/without_options.rb
[benchmark_with_defaults]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/with_defaults.rb
[benchmark_with_types]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/with_types.rb
[benchmark_with_types_and_defaults]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/with_types_and_defaults.rb
[benchmark_params]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/params.rb
