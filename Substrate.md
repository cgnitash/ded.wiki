A Substrate is something that has behavior, and can be affected by things around it, and can affect things in turn. These things are variously referred to as, agent, entity, organism, etc. Typically, substrates are the primary concept under investigation, since that is usually the concept undergoing selection, and as a result, where the unknown behaviors arise from, and why simulations are needed in the first place. A component can, and should be implemented as a Substrate, if reasonable semantics can be provided for the following concepts   

* tick 

This is the smallest discrete unit of time that this substrate can be asked to do its thing. i.e. every time tick is called on a substrate, the substrate experiences 1 unit time of its life. Within that unit of time, a substrate can obviously do arbitrarily complex computations that take arbitrary amounts of real time.

* input 

A substrate must define what sorts of signals it can receive from the outside. This set can be empty (not very useful), or infinite (more useful, if it's reasonable to define a Substrate that can respond to any Signal), or any finite set of signals. e.g. a Substrate might be able to distinguish between exactly 4 types of input, namely, a sound wave,  a set of smells, and 2 different images. Note that multiple signals of the identical type can be distinguished.
 
* output

Same as inputs, except obviously, that these are signals that the Substrate sends to the outside.

* mutate

The substrate can by modified in some way. Strictly speaking, this is not necessary, but failure to do so, results in evolutionary dynamics that are unsurprisingly uninteresting.

There are other concepts that a Substrate might satisfy, that are not necessary, but mean that they can be used in additional ways. Not providing these definitions means an implicit no-op on these calls.

---------

Here's an example Substrate, a Markov Brain. Like all other components, this is just a class with the name you want, and public functions that satisfy the interface specified above

```c++
class markov_brain
{

public:

  // this is a required function that allows a component to hook up with the rest
  void configuration(ded::specs::SubstrateSpec &es)
  {
    // every parameter needs to be given a name, and a member variable
    // that it binds to. Arbitrary constraints can be added to the value of the
    // parameter as a lambda
    es.parameter("inputs", input_);
    es.parameter("outputs", output_);
    es.parameter("hiddens", hidden_);

    // input/output signal names are bound to specific types 
    es.input("in_sense", "<double,inputs>");
    es.output("out_sense", "<double,outputs>");

    // if the organism is constructed from genomes, they are bound to a 
    // specific genome specification
    es.encoding("genome", genome_spec_);
    // and the genome is then recursively configured with the provided specification
    genome_.configure(genome_spec_);

    // other arbitrary setup as needed
  }

  // required function that implements mutation of an organism
  void mutate()
  {
    // this typically involves mutating the genomes if any, 
    // and reconstrcuting the organism
  }

  void input(std::string name, ded::concepts::Signal sig)
  {
    // the 'name' here is one of the inputs specified as a parameter
    // the underlying type of the signal can will match exactly the type specified
    // for the name, and can be extracted here
    auto v = std::any_cast<std::vector<double>>(sig);  // e.g.
  }

  ded::concepts::Signal output(std::string name)
  {
    // similar to the input function, but the other way around
    // simply return an object that corresponds exactly to the type
    // specified as a parameter for the name
  }

  // required function that simulates a single unit of time from the organism perspective
  void tick()
  {
    // whatever happens in a single unit of time
    // is implemented here
  }


  private:

  // you can do anything here, but certain things are required
  
  // variables that are used in 'configuration' need to be declared
  // and given a default initial value
  long input_  = 10;
  long output_ = 10;
  long hidden_ = 10;
  ded::concepts::Encoding  genome_;
  
  // this includes the specifications for the variables,
  // since they may be components themselves
  ded::specs::EncodingSpec genome_spec_ = genome_.publishConfiguration();
  std::vector<double> buffer_;

};
```

As with all components, once implemented, simply add this name (along with the type) to `components.cfg` and run `./builder` and `make ded`.