# Summary

* We tried distributed training for upto 16 workers for multiple combinations of batch_size and output_dim in the modes dist_sync and dist_async. 

* The dist_async seems to scale much better compared to dist_sync and we get almost linear speedups. Dist_sync doesn't give linear speedup for more than 2 machines in most cases. 

* For dist_async, we are able to get close to linear speedup upto 8 machines for the combination of batch_size and output_dim tested below. For more details please take a look at the dist_sync and dist_async data below.

## Dataset

### avazu dataset (Dist sync mode)

#### batch_size = 8192, output_dim = 1024

|device|num_workers|runtime(s) / epoch|Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 36.3758130074 | 1.00 |
|cpu/32 cores| 2 | 22.0839009285 | 1.64 |
|cpu/32 cores| 4 | 12.7747744322 | 2.85 |
|cpu/32 cores| 8 | 6.9007114172 | 5.27 |
|cpu/32 cores| 12 | 12.4136984348 | 2.93 |
|cpu/32 cores| 16 | 9.30134546757 | 3.91 |

#### batch_size = 32784, output_dim = 1024

|device|num_workers|runtime(s) / epoch|Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 18.9046385288 | 1.00 |
|cpu/32 cores| 2 | 8.12367641926 | 2.32 |
|cpu/32 cores| 4 | 5.31527853012 | 3.56 |
|cpu/32 cores| 8 | 2.56273150444 | 7.38 |
|cpu/32 cores| 12 | 5.10147607327 | 3.70 |
|cpu/32 cores| 16 | 4.23134636879 | 4.47 |

#### batch_size = 8192, output_dim = 2048

|device|num_workers|runtime(s) / epoch|Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 2 | 34.2343200445 | 1.00 |
|cpu/32 cores| 4 | 17.4517123699 | 1.96 |
|cpu/32 cores| 8 | 7.90580999851 | 4.33 |
|cpu/32 cores| 12 | 6.31296598911 | 5.42 |
|cpu/32 cores| 16 | 4.4458065033 | 7.70 |

### avazu dataset (Dist async mode)

#### batch_size = 32784, output_dim = 1024, rwi = runtime of worker i

|device|num_workers| Median runtime of workers | Median speedup | Average runtime/worker|Speedup|rw0|rw1|rw2|rw3|rw4|rw5|rw6|rw7|rw8|rw9|rw10|rw11|rw12|rw13|rw14|rw15|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|cpu/32 cores|1|16.76166511|1|16.76166511|1|16.76166511||||||||||||||||
|cpu/32 cores|2|7.857704223|2.133150426|7.857704222|2.133150426|7.720387459|7.995020986|||||||||||||||
|cpu/32 cores|4|4.273929596|3.921839313|4.424339801|3.788512153|4.481411576|3.91081202|4.066447616|5.238687992|||||||||||||
|cpu/32 cores|8|2.013431013|8.324926459|2.091572255|8.013906795|1.871977329|2.263828516|2.216070056|1.950397491|2.008134007|2.018728018|1.906186581|2.497256041|||||||||
|cpu/32 cores|12|1.869431019|8.966185403|1.802727918|9.297945042|1.410621881|1.44164145|1.393080354|1.478391528|1.4408741|1.973741055|2.046558976|2.566817522|1.905987024|2.105857015|2.036289096|1.832875013|||||
|cpu/32 cores|16|1.574629009|10.64483445|1.566672467|10.69889557|1.129211426|1.521003485|1.53738749|1.596761465|1.663836956|1.495988607|1.583334088|1.616032958|1.617837071|1.558385491|1.565923929|1.845150948|1.563693523|1.625649452|1.505968571|1.640594006|


### kdda dataset (Dist sync mode)

#### batch_size: 4096, output_dim = 8

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 10.0774040222 | 1.00 |
|cpu/32 cores| 2 | 6.25092601776 | 1.61 |
|cpu/32 cores| 4 | 6.27607417107 | 1.60 |
|cpu/32 cores| 8 | 5.36280703545 | 1.88 |
|cpu/32 cores| 12 | 6.18298983574 | 1.62 |
|cpu/32 cores| 16 | 5.57703089714 | 1.80 |

#### batch_size = 4096, output_dim = 32

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 17.3081809282 | 1.00 |
|cpu/32 cores| 2 | 10.4904680252 | 1.65 |
|cpu/32 cores| 4 | 10.5217988491 | 1.65 |
|cpu/32 cores| 8 | 7.19642806053 | 2.40 |
|cpu/32 cores| 12 | 7.55449104309 | 2.29 |
|cpu/32 cores| 16 | 6.91848897934 | 2.50 |

#### batch_size = 4096, output_dim = 64

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 25.5445386171 | 1.00 |
|cpu/32 cores| 2 | 15.9215431213 | 1.60 |
|cpu/32 cores| 4 | 13.866453886  | 1.84 |
|cpu/32 cores| 8 | 9.98827886581 | 2.55 |
|cpu/32 cores| 12 | 10.2810430527 | 2.48 |
|cpu/32 cores| 16 | 9.05991292 | 2.81 |

#### batch_size = 16384, output_dim = 32

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 7.42578446865 | 1.00 |
|cpu/32 cores| 2 | 5.33661293983 | 1.39 |
|cpu/32 cores| 4 | 5.14095497131 | 1.44 |
|cpu/32 cores| 8 | 4.677698493 | 1.58 |
|cpu/32 cores| 12 | 4.35886645317 | 1.70 |
|cpu/32 cores| 16 | 4.75625407696 | 1.56 |

#### batch_size = 16384, output_dim = 32

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 6.75992846489 | 1.00 |
|cpu/32 cores| 2 | 5.64837086201 | 1.20 |
|cpu/32 cores| 4 | 5.22829556465 | 1.29 |
|cpu/32 cores| 8 | 3.8294314146 | 1.76 |
|cpu/32 cores| 12 | 11.6866250038 | 0.57 |
|cpu/32 cores| 16 | 10.5089933872 | 0.64 |

### kdda dataset (Dist async mode)

#### batch_size = 4096, output_dim = 8, rwi = runtime of worker i

|device|num_workers| Median runtime of workers | Median speedup | Average runtime/worker|Speedup|rw0|rw1|rw2|rw3|rw4|rw5|rw6|rw7|rw8|rw9|rw10|rw11|rw12|rw13|rw14|rw15|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|cpu/32 cores|1|10.07473|1|10.07473|1|10.07473||||||||||||||||
|cpu/32 cores|2|5.288614691|1.904984687|5.28861469|1.904984687|5.500032902|5.077196479|||||||||||||||
|cpu/32 cores|4|2.886935532|3.489766186|3.275017321|3.076237165|2.651123881|2.856171608|2.917699456|4.675074339|||||||||||||
|cpu/32 cores|8|1.369229555|7.357955401|1.384763941|7.275413305|1.328104496|1.339242578|1.315403104|1.358404517|1.380054593|1.411298156|1.448812008|1.496792078|||||||||
|cpu/32 cores|12|0.987219274|10.20515935|1.033098916|9.751950991|1.087521434|0.980872989|0.969144344|0.923078895|1.056024432|1.034581423|0.973219037|1.513654947|0.923331022|0.926878452|1.01531446|0.993565559|||||
|cpu/32 cores|16|0.865103484|11.64569348|0.911292464|11.05542996|0.757133961|0.789197564|0.79468441|0.818804026|0.787031531|0.828942537|0.880917549|0.864176989|0.851376414|0.916435003|0.91760397|1.015056133|0.994730473|1.222305059|1.276253819|0.866029978|

### Criteo dataset (Dist sync mode)

#### batch_size = 4096, output_dim = 32

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 6.39144146442 | 1.00 |
|cpu/32 cores| 2 | 3.68588066101 | 1.73 |
|cpu/32 cores| 4 | 3.31053507328 | 1.93 |
|cpu/32 cores| 8 | 2.08991396427 | 3.05 |
|cpu/32 cores| 12 | 6.34300339222 | 1.01 |
|cpu/32 cores| 16 | 4.085318923 | 1.56 |

#### batch_size = 16384, output_dim = 32

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 2.94400346279 | 1.00 |
|cpu/32 cores| 2 | 2.61742794514 | 1.12 |
|cpu/32 cores| 4 | 2.88333809376 | 1.02 |
|cpu/32 cores| 8 | 2.75594806671 | 1.06 |
|cpu/32 cores| 12 | 5.53304100037 | 0.53 |
|cpu/32 cores| 16 | 4.4876819849 | 0.65 |

#### batch_size = 32768, output_dim = 32

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 2.87920737267 | 1.00 |
|cpu/32 cores| 2 | 1.59719455242 | 1.80 |
|cpu/32 cores| 4 | 2.31125032902 | 1.24 |
|cpu/32 cores| 8 | 2.03354299068 | 1.41 |

#### batch_size = 4096, output_dim = 8

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 3.77005791664 | 1.00 |
|cpu/32 cores| 2 | 2.80378103256 | 1.34 |
|cpu/32 cores| 4 | 1.68668365479 | 2.23 |
|cpu/32 cores| 8 | 2.15567946434 | 1.74 |
|cpu/32 cores| 12 | 4.77886462212 | 0.78 |
|cpu/32 cores| 16 | 3.95124304295 | 0.95 |

#### batch_size = 4096, output_dim = 64

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 7.813346982 | 1.00 |
|cpu/32 cores| 2 | 5.32351255417 | 1.46 |
|cpu/32 cores| 4 | 3.38565468788 | 2.30 |
|cpu/32 cores| 8 | 2.63948786259 | 2.90 |
|cpu/32 cores| 12 | 6.27541100979 | 1.24 |
|cpu/32 cores| 16 | 3.96238899231 | 1.97 |

### Criteo dataset (Dist async mode)
#### batch_size = 4096, output_dim = 32

|device|num_workers| Median runtime of workers | Median speedup | Average runtime/worker|Speedup|rw0|rw1|rw2|rw3|rw4|rw5|rw6|rw7|rw8|rw9|rw10|rw11|rw12|rw13|rw14|rw15|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|cpu/32 cores|1|5.558195114|1|5.558195114|1|5.558195114||||||||||||||||
|cpu/32 cores|2|3.005163551|1.849548293|3.00516355|1.849548293|2.709380627|3.300946474|||||||||||||||
|cpu/32 cores|4|1.393529356|3.988574114|1.555594563|3.573035831|1.329537511|1.367414117|1.419644594|2.105782032|||||||||||||
|cpu/32 cores|8|0.799400688|6.952952632|0.814419433|6.824732915|0.705844998|0.735914469|0.768995523|0.783132911|0.815668464|0.834575534|0.872591615|0.998631954|||||||||
|cpu/32 cores|12|0.775345504|7.168668787|0.833898594|6.66531297|0.663639069|0.695558548|0.675778866|0.680299401|0.724871516|0.766037583|0.824985862|0.847278953|0.784653425|0.890285969|1.383273482|1.070120454|||||
|cpu/32 cores|16|0.724418283|7.672632301|0.752157368|7.389670503|0.57180357|0.723650575|0.658660054|0.709668994|0.710611582|0.734459162|0.67770946|0.694684505|0.705137491|0.72518599|0.744078517|0.789204597|0.744616508|0.796233416|1.13111949|0.917693973|
