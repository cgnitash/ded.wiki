
There are 5 kinds of things that ded cares about. 

 1. Encoding (Genome)

This is also known as genome in various contexts. Basically, it's the information carrying part of an organism. DNA would be a real world example of this. Components of this kind typically don't have any interesting behavior on their own (other than the fact that they encode an organism, which has very interesting behavior). They're usually static, or unchanging, during the lifetime of an organism. This is the unit upon which evolution acts.

 2. Substrate (Organism)

This is also referred to as organism, agent, entity, etc. It's the thing that has the behavior one is usually interested in understanding. An organism is typically constructed from an Encoding. Organisms interact with their environment, and with other organisms. 

 3. Population

This is just a collection of organisms. It's convenient to be able to talk about entire populations of organisms, for experiments that want to understand population dynamics. It's also often the case that I want to generate data at the population level, rather than at an organism level.

 4. Process (Environment)

This covers what is known in various contexts as worlds, environments, etc. This also encompasses selection methods. A Process simply takes a Population, does stuff to it, and returns a new Population. The stuff can be arbitrarily complex, and can involve other nested Processes. For example, a simple evolution loop would consist of a fitness function, and a selection mechanism. 

 5. Signal (Data)

This is the information that is passed between organisms, between organisms, and the environment, etc. Since Signals are the communication mechanism between all the components, there are also specific things related to Signals, namely 1) Tags: these are just Signals that can be added to organisms, and are a way for Processes to communicate the result of evaluating a Population. And 2) Converters: These are basically functions that convert one signal type to another. This is very helpful when composing different components, since the interfaces of each component might need a little tweaking to match other components.

----------

See the wiki pages for each component type, if you want to write your own components. In all cases, if you write a component of type `c_type` named `c_name` (i.e. the class is named `c_name`), then you need to add a folder named `c_name` under `user/c_type/`, and the files need to be named `c_name.cpp` and `c_name.hpp`. 

After this, add `c_type:c_name` to `components.cfg`, then run `./builder` and `make ded`.