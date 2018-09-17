Multithreading can be configured on GeneticSharp using the ParallelTaskExecutor. This ITaskExecutor's implementation allows you to define how many threads will be used to run the fitness function in parallel.

GeneticSharp use the LinearTaskExecutor by default, so use the code below to configure it to multithreading:

```csharp
var taskExecutor = new ParallelTaskExecutor();
taskExecutor.MinThreads = 100;
taskExecutor.MaxThreads = 100;

var ga = new GeneticAlgorithm(...);
ga.TaskExecutor = taskExecutor;
````


