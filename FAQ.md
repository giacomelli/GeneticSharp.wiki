### How can I change the mutation rate?
The mutation rate can be changed on MutationProbability property of GeneticAlgorithm class:
```csharp
var ga = new GeneticAlgorithm(population, fitness, selection, crossover, mutation);
ga.MutationProbability = 0.2f;
ga.Start();
````

### How can I change the size of the population?
The Population class allows you to define the minimum and maximum size of a population in the constructor:
```csharp
// The line below will create a population that has a min size of 50 chromosomes and a max size of 70 chromosomes.
var population = new Population (50, 70, chromosome);
var ga = new GeneticAlgorithm(population, fitness, selection, crossover, mutation);
ga.Start();
````

### How can I define the maximum generation number of the genetic algorithm?
When the method Start of GeneticAlgorithm is called, the GA will run until the current termination be reached.
You can define the termination in the Termination property.

The default termination property is one generation:
```csharp
ga.Termination = new GenerationNumberTermination(1);
````

If you want to run your GA until 100 generations, just set it:
```csharp
ga.Termination = new GenerationNumberTermination(100);
ga.Start();
````
### How can I use NSGA-II or other multi-objective GAs with GeneticSharp?
GeneticSharp does not support multi-objective GAs and there is no plan for something like this, but feel free to implement it and open a pull request.

### What is the default mutation probability?
The default mutation probability is defined in the constant GeneticAlgorithm.DefaultMutationProbability. The current value is 0.1f;

### Your question is not here?
Take a look on the [issues with "question" tag.](https://github.com/giacomelli/GeneticSharp/issues?utf8=%E2%9C%93&q=label%3Aquestion+)