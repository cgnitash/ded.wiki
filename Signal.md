A signal represents some packet of data, and is a just a type in C++. That's it, any type *should* just work, including custom types. For any type `T`, you also automatically get to use a `std::vector<T>` without having to specify a collection of that type.

-----------

**Converter**

This is a mechanism that allows signals to be passed from one component to another, even if those components have completely unrelated signals in their interface.

If you want to use a type that has not been used before, or you want a converter that converts from one signal to another, you can write one yourself. An example of such a converter is `$add` that takes in a `std::vector<double>` of any size and adds a numeric value to each `double` in the `vector`.

```c++
class add
{
  public:
  
  // required function to hook into other components
  void configuration(ded::specs::ConverterSpec &es)
  {
    // parameters
    es.parameter("by", by_);

    // required binding types
    es.bindFrom("<double,_>");  // accepts a vector of double of any size
    es.bindTo("<double,_>");    // returns a vector of double of same size
  }

  ded::concepts::Signal convert(ded::concepts::Signal s)
  {
    auto v = std::any_cast<std::vector<double>>(s);
    auto res = v;
    for (auto & i : res)
      i += by;
    return res;
  }

  private:

  // member variables bound to parameters
  double by_ = 0;
  
  // arbitrary implementation details ...
};
```

To use this converter, add it to `components.cfg` and run `./builder` and `make ded`.
