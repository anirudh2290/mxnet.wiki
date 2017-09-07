## CSR vs Dense Storage Comparison

**Dimensions: 128 * 1M, rhs_density = 5%**
* Allocated a uniformly distributed ndarray for sparse and dense of shape (128, 1M) and compared peak memory consumption

|Density(%)|Peak Memory Consumption (Sparse) | Peak Memory Consumption (Dense) | Ratio of Memory Consumption |
| --- | --- | --- | --- |
|0.01|29|1456|50.20689655|
|0.02|32|1456|45.5|
|0.04|34|1456|42.82352941|
|0.08|40|1456|36.4|
|0.16|53|1456|27.47169811|
|0.32|78|1456|18.66666667|
|0.64|130|1456|11.2|
|1.28|232|1456|6.275862069|
|2.56|437|1456|3.33180778|
|5.12|846|1456|1.721040189|
|10.24|1626|1456|0.895448954|

## dot(csr, rsp) vs dot(dense, dense) Peak Memory consumption Comparison
* rhs_density is the same as lhs_density

|Density(%)|Peak Memory Consumption (Sparse) | Peak Memory Consumption (Dense) | Ratio of Memory Consumption |
| --- | --- | --- | --- |
|0.01|52|1575|30.28846154|
|0.02|52|1575|30.28846154|
|0.04|54|1575|29.16666667|
|0.08|57|1575|27.63157895|
|0.16|65|1575|24.23076923|
|0.32|87|1575|18.10344828|
|0.64|132|1575|11.93181818|
|1.28|221|1575|7.126696833|
|2.56|400|1575|3.9375|
|5.12|758|1575|2.077836412|
|10.24|1480|1575|1.064189189|