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
         Core Struct:  4269121.3 i/s
        value_struct:  4245105.0 i/s - same-ish: difference falls within error
          plain Ruby:  4020812.3 i/s - 1.06x  slower
     dry-initializer:  2293307.2 i/s - 1.86x  slower
             concord:  1327294.8 i/s - 3.22x  slower
              values:   594452.4 i/s - 7.18x  slower
         attr_extras:   537393.7 i/s - 7.94x  slower
```

Version `1.0.0` becomes 50% slower compared to `0.11.0` because of new features like the following:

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

### With Type Constraints

Results for [the examples][benchmark_with_types]

```
          plain Ruby:  1533004.5 i/s
     dry-initializer:  1212629.0 i/s - 1.26x  slower
     fast_attributes:   554647.9 i/s - 2.76x  slower
              virtus:   146798.5 i/s - 10.44x  slower
```

### With Default Values

Results for [the examples][benchmark_with_defaults]

```
          plain Ruby:  3243734.9 i/s
     dry-initializer:   591520.7 i/s - 5.48x  slower
              kwattr:   584134.9 i/s - 5.55x  slower
         active_attr:   297999.2 i/s - 10.89x  slower
```

To recap, `dry-initializer` is still a fastest DSL for rubies 2.2+.
Possibly you shouldn't need it in cases when core `Struct` is sufficient.

[benchmark_without_options]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/without_options.rb
[benchmark_with_defaults]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/with_defaults.rb
[benchmark_with_types]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/with_types.rb
[benchmark_with_types_and_defaults]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/with_types_and_defaults.rb
[benchmark_params]: https://github.com/dryrb/dry-initializer/blob/master/benchmarks/params.rb
