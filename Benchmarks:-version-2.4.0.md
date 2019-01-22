``` ini

BenchmarkDotNet=v0.11.3, OS=macOS Sierra 10.12.6 (16G1510) [Darwin 16.7.0]
Intel Core2 Duo CPU P8600 2.40GHz, 1 CPU, 2 logical and 2 physical cores
.NET Core SDK=2.1.503
  [Host] : .NET Core 2.1.7 (CoreCLR 4.6.27129.04, CoreFX 4.6.27129.04), 64bit RyuJIT
  Core   : .NET Core 2.1.7 (CoreCLR 4.6.27129.04, CoreFX 4.6.27129.04), 64bit RyuJIT

Job=Core  Runtime=Core  MaxIterationCount=20  
MinIterationCount=15  
```

# Chromosomes
|        Method |     Mean |     Error |    StdDev | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|-------------- |---------:|----------:|----------:|------------:|------------:|------------:|--------------------:|
|       Integer | 10.04 us | 0.0999 us | 0.0935 us |      4.0588 |           - |           - |             6.24 KB |
| FloatingPoint | 34.65 us | 0.8476 us | 0.9421 us |      7.6294 |           - |           - |            11.78 KB |

# Crossovers
|                       Method | NumberOfCities |       Mean |       Error |      StdDev |     Median | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|----------------------------- |--------------- |-----------:|------------:|------------:|-----------:|------------:|------------:|------------:|--------------------:|
|         ThreeParentCrossover |             10 |   6.911 us |   0.1383 us |   0.1358 us |   6.923 us |      1.6785 |           - |           - |             2.58 KB |
|             UniformCrossover |             10 |   7.583 us |   0.0735 us |   0.0614 us |   7.590 us |      1.6785 |           - |           - |             2.58 KB |
|            OnePointCrossover |             10 |   8.103 us |   0.1232 us |   0.1152 us |   8.092 us |      1.9531 |           - |           - |             3.02 KB |
|        CutAndSpliceCrossover |             10 |   8.639 us |   0.1505 us |   0.1257 us |   8.632 us |      2.0599 |           - |           - |             3.18 KB |
|            TwoPointCrossover |             10 |   8.728 us |   0.1499 us |   0.1402 us |   8.726 us |      2.1210 |           - |           - |             3.26 KB |
|          AlternatingPosition |             10 |  12.406 us |   0.2395 us |   0.2240 us |  12.331 us |      2.7008 |           - |           - |             4.15 KB |
|             OrderedCrossover |             10 |  14.123 us |   0.2568 us |   0.2402 us |  14.107 us |      3.6926 |           - |           - |             5.68 KB |
|     PartiallyMappedCrossover |             10 |  21.410 us |   0.3160 us |   0.2801 us |  21.469 us |      6.3477 |           - |           - |             9.78 KB |
|               CycleCrossover |             10 |  22.641 us |   0.4398 us |   0.4889 us |  22.698 us |      6.2256 |           - |           - |             9.58 KB |
|       PositionBasedCrossover |             10 |  25.955 us |   0.5180 us |   0.4845 us |  26.005 us |      5.9204 |           - |           - |             9.14 KB |
|          OrderBasedCrossover |             10 |  29.770 us |   0.5217 us |   0.4624 us |  29.828 us |      7.2632 |           - |           - |            11.17 KB |
| VotingRecombinationCrossover |             10 |  33.085 us |   0.5792 us |   0.5135 us |  33.084 us |      6.8970 |           - |           - |            10.61 KB |
|         ThreeParentCrossover |            100 |  75.319 us |   1.5213 us |   1.7519 us |  74.704 us |     10.7422 |           - |           - |            16.64 KB |
|            OnePointCrossover |            100 |  75.652 us |   1.5187 us |   1.7490 us |  75.258 us |     11.9629 |           - |           - |            18.48 KB |
|            TwoPointCrossover |            100 |  90.742 us |  18.5979 us |  20.6715 us |  79.066 us |     12.0850 |           - |           - |            18.73 KB |
|        CutAndSpliceCrossover |            100 |  99.769 us |  25.5935 us |  28.4471 us |  88.875 us |     13.0615 |           - |           - |            20.07 KB |
|             UniformCrossover |            100 | 107.274 us |  15.7217 us |  18.1051 us | 108.881 us |     10.7422 |           - |           - |            16.64 KB |
|             OrderedCrossover |            100 | 157.478 us |  26.6165 us |  29.5841 us | 150.944 us |     24.6582 |           - |           - |               38 KB |
|          AlternatingPosition |            100 | 293.987 us |   5.7707 us |   5.1156 us | 292.043 us |     18.5547 |           - |           - |            28.55 KB |
|       PositionBasedCrossover |            100 | 493.340 us | 167.7945 us | 186.5031 us | 389.620 us |     43.4570 |           - |           - |            66.82 KB |
|     PartiallyMappedCrossover |            100 | 597.768 us |  45.6311 us |  48.8247 us | 580.283 us |    147.4609 |           - |           - |           227.73 KB |
|          OrderBasedCrossover |            100 | 681.966 us | 177.1911 us | 204.0536 us | 618.629 us |     56.6406 |           - |           - |            87.95 KB |
|               CycleCrossover |            100 | 682.751 us |  13.3868 us |  13.1476 us | 685.207 us |    145.5078 |           - |           - |            223.5 KB |
| VotingRecombinationCrossover |            100 | 749.306 us | 253.9109 us | 282.2213 us | 681.520 us |     63.4766 |           - |           - |            97.75 KB |

# Genetic Algorithnms
|               Method | NumberOfCities | MinPopulationSize | Generations |      Mean |     Error |    StdDev | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|--------------------- |--------------- |------------------ |------------ |----------:|----------:|----------:|------------:|------------:|------------:|--------------------:|
|   LinearTaskExecutor |             10 |                50 |        1000 |  4.807 us | 0.3050 us | 0.3132 us |      1.1215 |           - |           - |             1.73 KB |
|      TplTaskExecutor |             10 |                50 |        1000 |  5.846 us | 0.8966 us | 1.0325 us |      1.1902 |           - |           - |             1.83 KB |
| ParallelTaskExecutor |             10 |                50 |        1000 |  6.648 us | 1.7661 us | 1.9631 us |      1.1292 |           - |           - |             1.74 KB |
| ParallelTaskExecutor |            100 |                50 |        1000 | 35.682 us | 1.0005 us | 1.1120 us |      5.2490 |           - |           - |             8.07 KB |
|   LinearTaskExecutor |            100 |                50 |        1000 | 36.487 us | 0.7320 us | 0.8137 us |      5.1880 |           - |           - |             8.05 KB |
|      TplTaskExecutor |            100 |                50 |        1000 | 42.722 us | 6.7001 us | 7.7159 us |      5.2490 |           - |           - |             8.16 KB |

# Mutations
|                  Method | NumberOfCities | Probability |      Mean |     Error |     StdDev | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|------------------------ |--------------- |------------ |----------:|----------:|-----------:|------------:|------------:|------------:|--------------------:|
|         UniformMutation |             10 |           1 |  4.423 us | 1.4841 us |  1.7091 us |      0.4425 |           - |           - |               704 B |
| ReverseSequenceMutation |             10 |           1 |  4.566 us | 0.8526 us |  0.9477 us |      0.8926 |           - |           - |              1413 B |
|           TworsMutation |             10 |           1 |  4.683 us | 1.9752 us |  2.2746 us |      0.5188 |           - |           - |               816 B |
|       InsertionMutation |             10 |           1 |  7.300 us | 2.2528 us |  2.4105 us |      1.1749 |           - |           - |              1856 B |
|  PartialShuffleMutation |             10 |           1 |  7.621 us | 0.1078 us |  0.0956 us |      1.5106 |           - |           - |              2381 B |
|         FlipBitMutation |            100 |           1 |  7.649 us | 0.4559 us |  0.4478 us |      1.6327 |           - |           - |              2575 B |
|    DisplacementMutation |             10 |           1 |  7.753 us | 0.9086 us |  1.0463 us |      1.1749 |           - |           - |              1857 B |
|         FlipBitMutation |             10 |           1 |  9.690 us | 1.9358 us |  2.2293 us |      1.6327 |           - |           - |              2570 B |
|         UniformMutation |            100 |           1 | 17.869 us | 0.4099 us |  0.4209 us |      2.7161 |           - |           - |              4304 B |
|           TworsMutation |            100 |           1 | 20.642 us | 1.4020 us |  1.4397 us |      3.0212 |           - |           - |              4776 B |
| ReverseSequenceMutation |            100 |           1 | 24.833 us | 1.5083 us |  1.5489 us |      3.5400 |           - |           - |              5615 B |
|       InsertionMutation |            100 |           1 | 27.332 us | 0.2926 us |  0.2594 us |      4.4556 |           - |           - |              7017 B |
|  PartialShuffleMutation |            100 |           1 | 39.189 us | 4.0846 us |  4.5400 us |      6.4697 |           - |           - |             10207 B |
|    DisplacementMutation |            100 |           1 | 39.642 us | 9.0834 us | 10.4605 us |      4.4556 |           - |           - |              7015 B |

# Randomizations
|                   Method |  Min | Max | ArrayLength |         Mean |       Error |      StdDev |       Median |  Ratio | RatioSD | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|------------------------- |----- |---- |------------ |-------------:|------------:|------------:|-------------:|-------:|--------:|------------:|------------:|------------:|--------------------:|
|     FastRandom_GetDouble | -100 | 100 |          10 |     7.879 ns |   1.2649 ns |   1.4060 ns |     7.031 ns |   1.00 |    0.00 |           - |           - |           - |                   - |
|      FastRandom_GetFloat | -100 | 100 |          10 |    11.599 ns |   3.6164 ns |   3.8695 ns |    11.735 ns |   1.52 |    0.57 |           - |           - |           - |                   - |
|        FastRandom_GetInt | -100 | 100 |          10 |    17.346 ns |   4.7949 ns |   5.3295 ns |    17.672 ns |   2.22 |    0.67 |           - |           - |           - |                   - |
|    FastRandom_GetEvenInt | -100 | 100 |          10 |    30.138 ns |   3.0671 ns |   3.0123 ns |    29.675 ns |   4.11 |    0.67 |           - |           - |           - |                   - |
|           Basic_GetFloat | -100 | 100 |          10 |    62.514 ns |   2.2264 ns |   2.4746 ns |    62.185 ns |   8.15 |    1.31 |           - |           - |           - |                   - |
|          Basic_GetDouble | -100 | 100 |          10 |    63.611 ns |   7.0876 ns |   7.8778 ns |    59.450 ns |   8.23 |    1.31 |           - |           - |           - |                   - |
|             Basic_GetInt | -100 | 100 |          10 |    64.486 ns |   0.8203 ns |   0.7673 ns |    64.573 ns |   8.94 |    0.67 |           - |           - |           - |                   - |
|          Basic_GetOddInt | -100 | 100 |          10 |    75.554 ns |   1.1844 ns |   1.1079 ns |    75.508 ns |  10.48 |    0.80 |           - |           - |           - |                   - |
|         Basic_GetEvenInt | -100 | 100 |          10 |    77.412 ns |   4.1711 ns |   4.4631 ns |    75.532 ns |  10.19 |    1.65 |           - |           - |           - |                   - |
|     FastRandom_GetOddInt | -100 | 100 |          10 |   141.579 ns |  69.3264 ns |  79.8363 ns |    94.902 ns |  19.48 |   12.50 |           - |           - |           - |                   - |
|       FastRandom_GetInts | -100 | 100 |          10 |   244.518 ns |  51.6508 ns |  57.4097 ns |   247.365 ns |  31.74 |    8.08 |      0.0405 |           - |           - |                64 B |
|            Basic_GetInts | -100 | 100 |          10 |   633.870 ns |  32.3544 ns |  34.6189 ns |   621.071 ns |  83.26 |   12.22 |      0.0401 |           - |           - |                64 B |
|      Basic_GetUniqueInts | -100 | 100 |          10 | 3,120.953 ns |  41.5307 ns |  38.8478 ns | 3,119.037 ns | 432.86 |   33.16 |      0.6142 |           - |           - |               968 B |
| FastRandom_GetUniqueInts | -100 | 100 |          10 | 3,768.567 ns | 808.8806 ns | 931.5081 ns | 3,468.825 ns | 481.45 |  130.69 |      0.6142 |           - |           - |               968 B |

# Reinsertions
|       Method |      Mean |    Error |   StdDev | Ratio | RatioSD | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|------------- |----------:|---------:|---------:|------:|--------:|------------:|------------:|------------:|--------------------:|
|      Uniform |  6.717 us | 1.249 us | 1.389 us |  1.00 |    0.00 |      1.0071 |           - |           - |             1.55 KB |
|      Elitist |  7.597 us | 1.947 us | 2.164 us |  1.16 |    0.37 |      0.8850 |           - |           - |             1.38 KB |
|         Pure | 19.034 us | 5.890 us | 6.783 us |  2.98 |    1.27 |      2.5635 |           - |           - |             3.96 KB |
| FitnessBased | 25.425 us | 5.164 us | 5.740 us |  3.99 |    1.43 |      3.2654 |           - |           - |             5.04 KB |

# Selections
|                      Method | ChromosomesNumber |      Mean |     Error |    StdDev | Ratio | RatioSD | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|---------------------------- |------------------ |----------:|----------:|----------:|------:|--------:|------------:|------------:|------------:|--------------------:|
|                       Elite |                 2 |  2.591 us | 0.5137 us | 0.5916 us |  1.00 |    0.00 |      0.4044 |           - |           - |               640 B |
|               RouletteWheel |                 2 |  3.853 us | 0.3728 us | 0.3989 us |  1.52 |    0.34 |      0.9689 |           - |           - |              1528 B |
| StochasticUniversalSampling |                 2 |  4.087 us | 0.5538 us | 0.6377 us |  1.63 |    0.34 |      0.9727 |           - |           - |              1536 B |
|                  Tournament |                 2 |  7.535 us | 0.5766 us | 0.6169 us |  2.98 |    0.66 |      0.8240 |           - |           - |              1304 B |
|                             |                   |           |           |           |       |         |             |             |             |                     |
|                       Elite |                 4 |  2.557 us | 0.1909 us | 0.2198 us |  1.00 |    0.00 |      0.4158 |           - |           - |               656 B |
| StochasticUniversalSampling |                 4 |  6.442 us | 1.2386 us | 1.4264 us |  2.55 |    0.67 |      1.5259 |           - |           - |              2400 B |
|               RouletteWheel |                 4 |  7.556 us | 2.2946 us | 2.6425 us |  2.99 |    1.09 |      1.5182 |           - |           - |              2393 B |
|                  Tournament |                 4 | 12.165 us | 0.5781 us | 0.6658 us |  4.79 |    0.52 |      1.4496 |           - |           - |              2296 B |

# Terminations
|            Method |      Mean |    Error |   StdDev | Ratio | RatioSD | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|------------------ |----------:|---------:|---------:|------:|--------:|------------:|------------:|------------:|--------------------:|
|  GenerationNumber |  90.24 us | 13.83 us | 15.37 us |  0.83 |    0.16 |     11.4746 |           - |           - |            17.73 KB |
|      TimeEvolving | 110.54 us | 13.57 us | 15.08 us |  1.00 |    0.00 |      7.6904 |           - |           - |            11.84 KB |
|  FitnessThreshold | 153.35 us | 42.43 us | 45.40 us |  1.42 |    0.51 |     18.5547 |           - |           - |            28.54 KB |
| FitnessStagnation | 185.26 us | 53.34 us | 57.07 us |  1.71 |    0.54 |     20.5078 |           - |           - |            31.62 KB |
|                Or | 188.36 us | 32.03 us | 32.89 us |  1.76 |    0.41 |      5.1270 |      1.7090 |           - |            17.37 KB |
|               And | 201.19 us | 42.65 us | 49.12 us |  1.86 |    0.55 |      4.8828 |      1.7090 |           - |            17.37 KB |
