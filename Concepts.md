ded is not aiming to be a general purpose entity-component-system, and so there are several concepts that are defined based upon the needs of evolutionary research.

* Signal
This is just a piece of information, or data. This is typically the method used by different components in the framework to interact with each other. e.g. numbers, images, light rays, sounds, etc are all things that should be implemented as Signal.

* Substrate
This is something that has behaviour, and can be affected by things around it, and can affect things in turn. Frameworks variously refer to instantiations of this concept as, agent, entity, substrate, organism, etc. Typically, substrates are the primary concept under investigation, since that is usually the concept undergoing selection, and as a result, where the unknown behaviours arise from, and why simulations are needed in the first place.
 Formally, a component can, and should be implemented as a Substrate, if reasonable semantics can be provided for the following concepts   
 tick: this is the smallest discrete unit of time that this substrate can be asked to do its thing. i.e. every time tick is called on a substrate, the substrate experiences 1 unit time of its life. Within that unit of time, a substrate can obviously do arbitrarily complex computations that take arbitrary amounts of real time.
 input: a substrate must define what sorts of signals it can recieve from the outside. This set can be empty (not very useful), or infinite (more useful, if it's reasonable to define a Substrate that can respond to any Signal), or any finite set of signals. e.g. a Substrate might be able to distinguish between exactly 4 types of input, namely, a sound wave,  a set of smells, and 2 different images. Note that multiple signals of the identical type can be distinguished.
 output: same as inputs, except obviously, that these are signals that the Substrate sends to the outside.
 mutate: the substrate can by modified in some way. Strictly speaking, this is not necessary, but failure to do so, results in evolutionary dynamics that are unsurprisingly uninteresting.
There are other concepts that a Substrate might satisfy, that are not necessary, but mean that they can be used in additional ways. Not providing these definitions means an implicit no-op on these calls.

Encoding: this is a piece of data from which Substrates can be constructed. Frameworks variously refer to instantiations of this concept as, genomes, genes, etc. For many research questions, this is the primary unit whose properties are being studied. A component can, and should be implemented as an Encoding if it satisfies the following concepts
 pointMutate: individual sites can be mutated
 copyChunk: chunks of sites can be copied to other locations
 delChunk:  chunks of sites can be deleted from various locations
 etc.
There are other concepts that an Encoding might satisfy, that are not necessary, but mean that they can be used in additional ways. Not providing these definitions means an implicit no-op on these calls.

* Population
This is a collection of Substrates.  Frameworks variously refer to instantiations of this concept as, population, species, etc. Implementations of this concept are often used to describe the collective behaviour of Substrates, and is the unit that allows for Substrates to have different properties, such as fitness, etc.  A component can, and should be implemented as a Population if it satisfies the following concepts
 size: this simply defines the number of Substrates that a population contains.
 getAsVector: this returns the collection of Substrates as a vector. Additional structural information can be provided, either by defining certain functionality, or by adding tags (which are basically signals) to the Substrates that contain that information.
 merge: A Population must be able to take in another population (containing the same kinds of Substrates), and merge that into its own collection of Substrates. 
 snapShot: store the current population to disk.
There are other optional functionalities that may be provided, typically to handle more advanced functionality such as lineage tracking, etc.

* Process
This is something that guides interactions between the various Substrates in a Population.  Frameworks variously refer to instantiations of this concept as, environment, world, fitness-function, optimiser, etc. Implementations of this concept are often used to allow for Substrates to have different properties, such as fitness, etc.  A component can, and should be implemented as a Population if it satisfies the following concepts
 evaluate: this means that a Process can take in a Population, do some actions on the Substrates in this population, such as reading/writing tags, interacting via Signals, killing some Substrates, having some Substrates reproduce, etc.

ded makes the observation that many components of frameworks are similar to each other, and further, that several components can be composed from other sub-components. This means that ded needs to provide a mechanism for composition that is easy to use, and easy to implement, again subject to the constraint that it should not unduly pessimise an implementation. Components in ded can be described in terms of other components, via an interface specification. Sub-components of a component can be used at any point that their interface satisfies all the constraints imposed by the component. 

