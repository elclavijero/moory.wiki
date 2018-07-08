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

# Extending the machine to produce output

Would you like our machine to have some effect on the world as it moves between its states?  Perhaps you might be interested in extending our machine so that it simulates the one depicted below:

![](images/home/abs_out.png)

Let's modify it by adding an output - `"yes"` - to the transition that leaves state `"0"` via `"a"`.  Before we do so, let's take a peek the machine's graph:

```ruby
machine.graph
=> {"0"=>{"a"=>{:state=>"1"}, "b"=>{:state=>"1"}}, "1"=>{"a"=>{:state=>"2"}, "b"=>{:state=>"1"}}, "2"=>{"a"=>{:state=>"2"}, "b"=>{:state=>"2"}}}
```

Yuk! Let's tidy that up a bit:

```ruby
{
  "0"=>{
    "a"=>{:state=>"1"},
    "b"=>{:state=>"1"}
  }, 
  "1"=>{
    "a"=>{:state=>"2"},
    "b"=>{:state=>"1"}
  }, 
  "2"=>{
    "a"=>{:state=>"2"},
    "b"=>{:state=>"2"}
  }
}
```

And that's the transition graph! (Hopefully you can see how it corresponds with the first diagram we looked at.)  Let's narrow it down to the transition we're about to modify:

```ruby
machine.graph['0']['a']
# => {:state=>"1"}
```

This tells us that, providing it is in state `"0"`, when the `"a"` stimulus is applied to our machine, it will resettle in state `"1"`.

Now if we do this:

```ruby
machine.load "0 : a / yes : 1"
```
and then inspect the same transition, we get something slightly different:

```ruby
machine.graph['0']['a']
# => {:state=>"1", :output=>"yes"}
```

This tells us that - on its way to settlement - the machine will output `"yes"`.  Let's try that, bearing in mind that we need our machine to be in state `"0"`:

```ruby
machine.state = '0'
# => "0"
machine.putm('a')
# => "1"
```

Did you expect `"yes"` to be written to `$stdout`?  It wasn't.  Instead of producing an output (whatever that means), the response to the given stimulus was to return the name of the settlement i.e. `"1"`.  What happened was that the machine found there to be output, but it did nothing with it because we haven't yet assigned an effector.

> > Effectors are the objects we use to handle transition output.  Any object that responds to `:call` can serve as an effector.

It is possible to assign effectors on a per-transition basis (and we'll call those *explicit effectors*), but let's save that for later.  Instead, we will assign something that is readily available to the fallback effector:

> > The *fallback effector* is an effector that the instances of Interpreter will invoke for _**every**_ transition lacking an explicit effector.  On calling the fallback effector, the interpreter will pass the transition's output (in this case `'yes'`) as an argument.  If there is no output, the fallback gets no arguments.  It is for this reason that to be capable of acting as a fallback effector, an object must be both callable and variadic.

```ruby
machine.fallback_effector = $stdout.method(:write)
# => #<Method: IO#write>
```

Now our transition should behave differently
```ruby
machine.state = '0'
# => "0"
machine.putm('a')
# yes=> "1"
```

Do you see how that `yes` was written to `$stdout` before the returned `"1"`? Well that's the effect of our effector.  Perhaps you don't like writing to `$stdout`.  Should that be the case, then let's pick another target: maybe a `StringIO`? (I really don't want to write a `proc`, yet)

```ruby
fb = StringIO.new
machine.fallback_effector = fb.method(:write)
```

Again...
```ruby
machine.state = '0'
machine.putm('a')
```

So what happened this time?  Look at this:
```ruby
>> fb.string
# => "yes"
```

Isn't that nice.  (Yawn...)

Here is what you should do to the machine if you want the all the output characteristics shown in the picture:

```ruby
machine.load """
0 : a / yes : 1
0 : b / no  : 2
1 : a / no  : 2
1 : b / yes : 1
2 : a / no  : 2
2 : b / no  : 2
"""
```

The graph would then be:
```ruby
{
  "0"=>{
    "a"=>{:state=>"1", :output=>"yes"},
    "b"=>{:state=>"2", :output=>"no"}
  }, 
  "1"=>{
    "a"=>{:state=>"2", :output=>"no"}, 
    "b"=>{:state=>"1", :output=>"yes"}
  }, 
  "2"=>{
    "a"=>{:state=>"2", :output=>"no"},
    "b"=>{:state=>"2", :output=>"no"}
    }
  }
```

Now put the machine in any state you like, feed it any strings you wish, and see what happens.  I'm going to drink some beer.  When I come back, I'll show you how to use explicit effectors.

