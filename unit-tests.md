## Introduction
For GeneticSharp we expected 100% of code coverage.

[![Coverage Status](https://sonarcloud.io/api/project_badges/measure?project=GeneticSharp&metric=coverage)](https://sonarcloud.io/dashboard?id=GeneticSharp)

You can see the current code quality status of project on our [Sonar Dashboard](https://sonarcloud.io/dashboard?id=GeneticSharp).

## Naming
We use [Roy Osherove's naming strategy](http://osherove.com/blog/2005/4/3/naming-standards-for-unit-tests.html), it's the following:

`UnitOfWork_StateUnderTest_ExpectedBehavior]`

Bellow some real samples from GeneticSharp's unit tests:

```csharp
[Test]
public void Constructor_NullSelection_Exception()
```

```csharp
[Test]
public void Start_ParallelManyGenerations_Optimization()
```

```csharp
[Test]
public void Start_ParallelManySlowFitness_Timeout()
```

```csharp
[Test]
public void ReplaceGene_ValidIndex_Replaced()
```