This is something that guides interactions between the various Substrates in a Population.  Frameworks variously refer to instantiations of this concept as, environment, world, fitness-function, optimizer, etc. Implementations of this concept are often used to allow for Substrates to have different properties, such as fitness, etc.  A component can, and should be implemented as a Process if it satisfies the following concepts

* evaluate

This means that a Process can take in a Population, do some actions on the Substrates in this population, such as reading/writing tags, interacting via Signals, killing some Substrates, having some Substrates reproduce, etc.

-------

An example of a Process that gives "fitness" to organisms would be `$forager`, an environment that has organisms running around a grid trying to eat food

```c++
class forager 
{
  public:

  // required function for specification of component
  void configuration(ded::specs::ProcessSpec &spec)
  {
    // settings for the grid like world
    spec.parameter("grid_size",grid_size_);
    spec.parameter("updates",updates_);
    // ... etc

    // specify how this Process interacts with organisms (Substrates)
    // name, signal type, and member variable of type (mentioned below) as a Signal-Conversion mechanism
    spec.input("line_of_sight","<double, sensor_range >",input_los);
    spec.output("action", "<double,2>", output_action);

    // tag (just a signal) that is added on to an organism after evaluation
    spec.postTag("food_eaten","double");

   // arbitrary initialization
  }

  ded::concepts::Population evaluate(ded::concepts::Population pop)
  {
    auto vec = pop.getAsVector();  // get the population
    for (auto &org : vec)
    {
      // do whatever calculations
      org.input(input_los, /* signal value */ );  // give input to the organism
      // run the org once
      org.tick();
      // read its outputs 
      org.output(output_action);
      // and interact with the process using output_action
      org.data.setValue("food_eaten", /* fitness value */ );
    }
  
    // put the "evaluated" population back into the original population
    pop.merge(vec);
    return pop;
  }
   
  private:

  // parameters specified in the configuration
  long   grid_size_    = 10;
  long   updates_      = 100;
  // ... etc

  // Signal-Conversion types that are bound to values
  ded::specs::ConversionSignatureSequence input_los;
  ded::specs::ConversionSignatureSequence output_action;

  // arbitrary internal implementation details
};
```

------------

An example of a Process that contains nested Processes would be `$sequence` which takes in a Population, passes it through 2 Processes in order, and returns the transformed Population

```c++
class sequence
{

  public:

  // required function for specification to allow interaction with other components
  void configuration(ded::specs::ProcessSpec &es)
  {
    // specify nested Processes with name, and Process variable
    es.nestedProcess("first", first_);
    es.nestedProcess("second", second_);
    // make the Processes
    first  = ded::makeProcess(first_);
    second = ded::makeProcess(second_);
    
    // other initialization
  }

  ded::concepts::Population evaluate(ded::concepts::Population pop)
  {
    // evaluate first Process
    pop = first.evaluate(pop);
    // evaluate first Process
    pop = second.evaluate(pop);

    return pop;
  }

private:

  // member variables used in specification (nested specifications)
  ded::specs::ProcessSpec first_{ "null_process" };
  ded::specs::ProcessSpec second_{ "null_process" };
  
  // member variables used in specification (actual Processes)
  ded::concepts::Process  first  = ded::makeProcess(first_);
  ded::concepts::Process  second = ded::makeProcess(second_);
};
```

To add a component, simply add this to `components.cfg` and run `./builder` and `make ded`.