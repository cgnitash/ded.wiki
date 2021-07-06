Once you've built and [installed](https://github.com/cgnitash/ded/wiki/Installation) ded, you can start using it. Before trying to use ded, take a quick look at the various [components]() that you should be aware of.

There are 5 kinds of things that ded cares about. 

 1. Encoding (Genome)

This is also known as genome in various contexts. Basically, it's the information carrying part of an organism. DNA would be a real world example of this. Components of this kind typically don't have any interesting behavior on their own (other than the fact that they encode an organism, which has very interesting behavior). They're usually static, or unchanging, during the lifetime of an organism. This is the unit upon which evolution acts.

 2. Substrate (Organism)

This is also referred to as organism, agent, entity, etc. It's the thing that has the behavior one is usually interested in understanding. An organism is typically constructed from an Encoding. Organisms interact with their environment, and with other organisms. 

 3. Population

This is just a collection of organisms. It's convenient to be able to talk about entire populations of organisms, for experiments that want to understand population dynamics. It's also often the case that I want to generate data at the population level, rather than at an organism level.

 4. Process

This covers what is known in various contexts as worlds, environments, etc. This also encompasses selection methods. A Process simply takes a Population, does stuff to it, and returns a new Population. The stuff can be arbitrarily complex, and can involve other nested Processes. For example, a simple evolution loop would consist of a fitness function, and a selection mechanism. 

 5. Signal

This is the information that is passed between organisms, between organisms, and the environment, etc. Since Signals are the communication mechanism between all the components, there are also specific things related to Signals, namely 1) Tags: these are just Signals that can be added to organisms, and are a way for Processes to communicate the result of evaluating a Population. And 2) Converters: These are basically functions that convert one signal type to another. This is very helpful when composing different components, since the interfaces of each component might need a little tweaking to match other components.


***

Now the way existing components in ded are used is through a scripting language. (The formal grammar of this language is -here-). At the very basic level, a script specifies a set of simulations. Let's try to build a simple simulation step by step.

First we can build a substrate. The available list of components can be seen by passing the `-l` flag to ded. We can pick the `$markov_brain` component, and override one of its parameters
```
__substrate e = $markov_brain
{
     #hiddens =   [ 2 3 4 ]
    hiddens = 2
    outputs = 2 
    inputs = 4
    genome = $encoding 
}
```
Here, `__substrate` is a special keyword that indicates we're starting to specify a Substrate component. `e` is the name of this component. This is just a local variable to the script, and is only for convenience. Within the braces, some of the parameters are overridden. The configuration of a component can be viewed by using the `-s` flag, which includes parameters. In this particular case, the `$markov_brain` component needs an encoding, for which we use the generic `$encoding` component.

Now we can build a population of these organisms. 
```
__population Population = $linear 
{ 
    size = 50 
    entity = !e 
    track_lineage = true 
}
```
The first line is basically the same as the previous section, except that the name `Population` is special. Every script must have one of these variables, and is treated by ded as the Population upon which evolution is to be "performed".

Now we can specify a Process that gives the organism in a population their "fitness". For this we can use the `$forager` component. It's basically a world that evaluates each organism in a grid and counts how much food they eat.
```
__process forage = $forager 	
{ 
    sensor_range = ^e-inputs
    ? food_eaten 5 
    action <- out_sense 
    line_of_sight -> in_sense 
}
```
There's some new stuff here, so let's take a look at each one. 

`sensor_range = ^e-inputs` means that the parameter `sensor_range`, which says how far an organism can see, should be exactly the same as the number of `inputs` that are fed to the Substrate `e` that was defined earlier (which is just a markov_brain). In this case, we could have hard-coded it as 4, but `input` may be varied, so it's nice to be able to refer to another parameter.

`? food_eaten 5` simply says that the `food_eaten` tag which is assigned to each organism should be stored to disk every 5 generations. Of course, meta data is stored as well, e.g. statistics about the population, lineage tracking if specified, etc.

`action <- out_sense` and `line_of_sight -> in_sense` are a way of specifying what the signals that are generated by a process mean to the substrate, and vice versa. If the components were written in such a way that the signals don't match up, an additional Converter can be provided, e.g. `action <- $slice { from = 0  to = 2 } <- out_sense`. In this case, it has no effect, since the output of the markov_brain specified earlier is already a range of 2 values.

But we've only specified the fitness function; evolution needs a selection mechanism as well (which is also a Process, since it deals with Populations). This can be specified by a `$sequence` component, where the population is passed from the fitness function to the selection mechanism
```
__process seq = $sequence  
{
    first = !forage 
    second = $elite_replacement { strength = 0.4 }
	
    first:food_eaten => second:value
}
```
The component `$sequence` has 2 sub-components `first` and `second` which do whatever they do; the `sequence` only passes a Population from `first` to `second`. The selection mechanism user here is `$elite_replacement`. I haven't refactored the component into a named variable, because it only overrides one parameter (the strength of selection). This doesn't matter to the script, and is a style choice. The line `first:food_eaten => second:value` means that the tag `food_eaten` should be treated as `value` which is what the selection mechanism uses to decide which organisms should reproduce.

Now for evolution, we need to do this over and over again, so we can use the `$cycle` component.
```
__process Process = $cycle  
{ 
    count = 1000
    world = !seq
}
```
This basically repeats the sequence of Processes `seq` that was defined earlier for a 1000 times. Note that `Process` is also a special variable name; every ded script must have one, and specifies the primary (top-level) Process that the Population is passed to.

That's it. Now that we've written a script, we can verify that it's correct with the `-v` flag. This is meant to be very fast, and is intended to produce high quality diagnostics, so that you can play around with the script interactively. Once the script is verified, you can run the simulation with the `-r` flag. This lets you specify the environment you want to run in, as well as the number of replicates you want to run.

Once the simulations are complete, you can analyze it with the `-a` flag. This lets you specify the tag that you want to observe. In the previous script, we only traced one tag, i.e. `food_eaten` so we specify that. This gives the following result

 