Welcome to the Moory Wiki!

You can use Moory to create finite machines of various kinds, using a simple plain-text specification language.

## A basic example

For example, suppose we have a machine that behaves like the one represented by this graph:

![](images/home/abs.png)

We can simulate the same in Moory.  Open up `irb` and describe the graph:

```ruby
graph = """
  0 : a : 1
  0 : b : 1
  1 : a : 2
  1 : b : 1
  2 : a : 2
  2 : b : 2
"""
```

Make sure to require 'moory', then instantiate an Interpreter:

```ruby
require 'moory'
machine = Moory::Interpreter.new
```

Load the graph into the machine:

```ruby
machine.load(graph)
```

Put the machine into one of its states...

```ruby
machine.state = '0'
```

... and send it some messages:

```ruby
machine.putm('a')
machine.putm('b')
machine.putm('b')
```

We can also ask it some questions:

```ruby
machine.state            # => "1"
machine.alphabet         # => #<Set: {"a", "b"}>
machine.receptors        # => #<Set: {"a", "b"}>
machine.understand?('a') # => true
machine.understand?('c') # => false
```

