Welcome to the Moory Wiki!

You can use Moory to create finite machines of various kinds, using a simple plain-text specification language.

## A basic example

Suppose you want a machine that behaves like the one represented by this graph:

![](images/home/abs.png)

Well, you can have one soon, thanks to Moory.  Open up `irb` and describe the graph:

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
# putm means: "PUT Message"
machine.putm('a')
machine.putm('b')
machine.putm('b')
```

Ask it some questions:

```ruby
machine.state            # => "1"
machine.states           # => #<Set: {"0", "1", "2"}>
machine.alphabet         # => #<Set: {"a", "b"}>
machine.receptors        # => #<Set: {"a", "b"}>
machine.understand?('a') # => true
machine.understand?('c') # => false
```

# Extending the machine to produce output

Wouldn't it be nice if our machine could have some effect on the world as it moves between its states?  Perhaps we might want it to simulate the one depicted below:

![](images/home/abs_out.png)

Let's modify the machine by adding an output to one of its transitions.  We'll configure it to output `"yes"` upon the transition leaving state `"0"` via `"a"`.  Before we do, let's take a peek the machine's graph, which is where the machine stores its transitions:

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

And that's the transition graph! Hopefully you can see how it corresponds with the first diagram we looked at.  Let's focus on the behaviour we're about to modify:

```ruby
machine.graph['0']['a']
# => {:state=>"1"}
```

This tells us that, providing it is in state `"0"`, when the `"a"` stimulus is applied to our machine, it will resettle in state `"1"`.

Now if we do this:

```ruby
machine.load "0 : a / yes : 1"
```

and inspect the graph again, we get something slightly different:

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

Did you expect `"yes"` to be written to `$stdout`?  It wasn't.  What happened was that the machine found output, but did nothing with it because we haven't yet assigned an *effector*.

> > Effectors are the objects we use to handle transition output.  Any object that responds to `:call` can serve as an effector.

It is possible to assign effectors on a per-transition basis (and we'll call those *explicit effectors*), but let's save that for later.  Instead, we will assign one of `$stdout`'s methods to the *fallback effector*:

> > The **fallback effector** is an effector that instances of Interpreter may invoke for any transition that lacks an explicit effector.  The default behaviour is to call the fallback effector even if the transition lacks output.  It is easy to change this behaviour, but we'll cover that later.

The interpreter will pass the transition's output (in this case `'yes'`) to the fallback effector as an argument.  If there is no output, the fallback gets no arguments.  For that reason, an object must be both callable and variadic, if it is to be used as a fallback effector.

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

Here is what you should do to the machine if you want all the output characteristics shown in the picture:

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

The graph should then be:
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


# Configuring explicit effectors

If you've come this far, you should have a machine that calls a fallback effector: either `$stdout.write`, a `StringIO` object, or something else if you were feeling adventurous.  To continue, please ensure that your machine is configured as follows:

```ruby
machine.load """
0 : a / yes : 1
0 : b / no  : 2
1 : a / no  : 2
1 : b / yes : 1
2 : a / no  : 2
2 : b / no  : 2
"""
machine.fallback_effector = $stdout.method(:write)
machine.state = '0'
```

We're going to create a `proc` and designate it as an explicit effector for one of our transitions. Which one though?  I suggest that we pick on the same transition we used in the previous section.  We redefine the transition:

```ruby
machine.load """
0 : a / yes / a_proc : 1
"""
```

At this point, the machine will know that it should use the effector named `'a_proc'` to handle this transition's output.  Look at its graph:

```ruby
{
  "0"=>{
    "a"=>{:state=>"1", :output=>"yes", :effector=>"a_proc"}
  }, 
  ...
}
```

We need to associate an actual callable object with that name.  That's done by populating the `effectors` map:

```ruby
machine.effectors = {
  'a_proc' => proc { |x| puts "I am a proc! My argument is: #{x}" }
}
```

That's all we need.  Test that transition!

```ruby
machine.state = '0'
machine.putm('a')
# I am a proc! My argument is: yes
# => "1"
```

Hopefully that should prove the explicit effector's involvement in handling the output for this particular transition.  If we guide our machine across a different arrow that also has output, we should see that the fallback is invoked:

```ruby
machine.putm('b')
# yes=> "1"
```

Indeed, that is the case.

# What about bad input?

If you are still awake after having read this far, then you're made of sterner stuff!  But I should warn you that you should take care operating machinery when tired or drowsy.  It can be dangerous.  Thankfully, Moory will not always punish you if your head falls on the keyboard.  Look at this:

```ruby
machine.state = '0'
machine.putm('aslkdalskjd')
# => nil
```

If you've been strictly following this example, then I'm pretty sure that your machine won't have a transition labelled `'aslkdalskjd'`.  If I'm correct, then you too will find that your machine hasn't budged:

```ruby
machine.state
# => "0"
```

Perhaps that is too permissive.  Try this:
```ruby
machine.default_proc = Moory::Interpreter::WARN

machine.putm('aslkdalskjd')
#Did not understand: aslkdalskjd
#=> nil
```

For something harsher still:
```ruby
machine.default_proc = proc { |msg|  raise "Head meets keyboard error.  Message was: #{msg}" }

machine.putm('aslkdalskjd')
# Traceback (most recent call last):
# ...
# RuntimeError (Head meets keyboard error.  Message was aslkdalskjd)
```

When you've learned your lesson, perhaps you can ask the machine to relax again:
```ruby
machine.default_proc = Moory::Interpreter::SKIP
```

Just know that you can change the behaviour anytime you like.


## Before you go

By now you should have a good idea of how to use a Moory Interpreter, and I hope you find it straightforward to do so.  Please come back soon, and explore the project's [examples directory](https://github.com/elclavijero/moory/tree/master/examples): I'll be posting more code there soon.
