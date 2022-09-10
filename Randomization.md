# RandomizationProvider
The pseudorandom numbers used by GeneticSharp are generated through `RandomizationProvider.Current` property.

The `Current` property holds an implementation of `IRandomization`. By default, an instance of `FastRandomRandomization` is available on this property.

# `IRandomization`s implementations
There are two implementations of `IRandomization` available on GeneticSharp:
* BasicRandomization: uses the `System.Random` class to generate thread-safe pseudorandom numbers.
* FastRandomRandomization: uses the `FastRandom` class to generate thread-safe pseudorandom numbers.

## Performance differences
You can see the differences in performance between `BasicRandomization` and `FastRandomRandomization` on our [performance page](https://docs.google.com/spreadsheets/d/e/2PACX-1vT-Qx3yGE8Na0DAlKCcwLYoH52fi85HJcu42nG4YGiNpZ7UXspKQpkpc4Dri5gIoYi2j6P7nihYKuzz/pubhtml).