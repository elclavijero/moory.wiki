# Transition Terminology

When browsing Moory's source, specs or examples you will encounter terms like:

* state
* stimulus
* output
* effector

If you are familiar with finite machines, then that list probably won't be surprising to you.  Nevertheless, you might want to read the following before attempting to configure a Moory Interpreter.

## States and stimuli

Let's begin with a picture:

![](images/terminology/figure_1.png)

It represents the graph of a simple machine capable of making one transition: it
can move from `0`, to `1` via the arrow labelled `a`.  That's all well and good, but we need
to describe machines in Moory's terms.  Here's how we do that for figure_1:

* The left circle - labelled '0' - is called a **state**;
* The right circle - labelled '1' - is also called a **state**;
* The label 'a' over the arrow is called a **stimulus**.

There are special names we can use to identify to which end of an transition a state belongs. When the state is found at the head of an arrow we call it a **settlement** (and sometimes a **target**). When found at the source of the arrow, we call it a **source**.


## Outputs

Consider this diagram:

![](images/terminology/figure_2.png)

It is almost identical to figure_1, but the label over the arrow has an additional component.  As before, the `a` to the left of the `/` represents a stimulus. However, the `x` to the right of the `/` represents what Moory knows as **output**.


## Effectors

Another diagram:

![](images/terminology/figure_3.png)

The difference between this machine and figure_2 is again in the label. The string on the right of the second `/` represents the *name* of an **effector**.  We'll cover effectors more thoroughly in another memo. For now just remember that we are specifying a name we will later use to identify a piece of code to be run when the machine follows this transition.

## Summary

One final diagram should suffice:

![](images/terminology/figure_4.png)

∎
