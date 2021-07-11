This is a collection of Substrates.  Frameworks variously refer to instantiations of this concept as, population, species, etc. Implementations of this concept are often used to describe the collective behaviour of Substrates, and is the unit that allows for Substrates to have different properties, such as fitness, etc.  A component can, and should be implemented as a Population if it satisfies the following concepts

* size

This simply defines the number of Substrates that a population contains.

* getAsVector

This returns the collection of Substrates as a vector. Additional structural information can be provided, either by defining certain functionality, or by adding tags (which are basically signals) to the Substrates that contain that information.
 
* merge

A Population must be able to take in another population (containing the same kinds of Substrates), and merge that into its own collection of Substrates. 

* snapShot

Store the current population to disk.

There are other optional functionalities that may be provided, typically to handle more advanced functionality such as lineage tracking, etc.

-------------

An example of a Population is `$linear` which simulates a well mixed population of one kind of organism

```c++
class linear
{
  public:
  
  // required function to interact with the rest of ded
  void configuration(ded::specs::PopulationSpec &ps)
  {
    // bind parameters
    ps.parameter("size", size_);
    ps.parameter("load_from", load_spec_);
    ps.parameter("track_lineage", track_lineage_);

    // bind Substrate type that this is a population of
    ps.nestedSubstrate(org_);

    // arbitrary setup
  }
 
  // returns size of population
  size_t size() const
  {
    // ...
  }

  // returns the entire current population as a vector
  std::vector<ded::concepts::Substrate> getAsVector() const 
  {
    // ...
  }

  // takes in a collection of organisms as a vector, and merges them
  // into the current population. This is where the handling of clones,
  // children, dead parents, etc, is handled
  void merge(std::vector<ded::concepts::Substrate>)
  {
    // ...
  }

  // other functions to allow for easier tracking of Population level statistics
  void snapShot(long) const;
  void pruneLineage(long);
  void flushUnpruned();

private:

  // member variables that are used in the specification
  bool track_lineage_{ false };
  long size_{ 100 };
  std::string load_spec_;
  
  // including nested Component specifications
  ded::specs::SubstrateSpec org_{ "null_substrate" };

  // arbitrary component specific implementation details
};
```

As usual, add this component to `components.cfg` to use it.