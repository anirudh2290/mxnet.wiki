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

|device|num_workers|rw0|rw1|rw2|rw3|rw4|rw5|rw6|rw7|rw8|rw9|rw10|rw11|rw12|rw13|rw14|rw15|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|cpu/32 cores| 1 | 16.7616651058 ||||||||||||||||
|cpu/32 cores| 2 | 7.7203874588 | 7.9950209856 |||||||||||||
|cpu/32 cores| 4 | 4.48141157627 |3.9108120203 |4.06644761562 |5.2386879921 |||||||||||||||
|cpu/32 cores| 8 | 1.87197732925 |2.26382851601 |2.21607005596 |1.95039749146 |2.00813400745 |2.01872801781 |1.90618658066 |2.49725604057 |||||||||
|cpu/32 cores| 12 | 1.41062188148 |1.44164144993 |1.39308035374 |1.47839152813 |1.44087409973 |1.97374105453 |2.04655897617 |2.56681752205 |1.90598702431 |2.10585701466 |2.03628909588 |1.83287501335 |||||
|cpu/32 cores| 16 | 1.12921142578 |1.52100348473 |1.53738749027 |1.59676146507 |1.66383695602 |1.49598860741 |1.58333408833 |1.61603295803 |1.61783707142 |1.55838549137 |1.56592392921 |1.84515094757 |1.56369352341 |1.62564945221 |1.50596857071 |1.64059400558 |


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

|device|num_workers|rw0|rw1|rw2|rw3|rw4|rw5|rw6|rw7|rw8|rw9|rw10|rw11|rw12|rw13|rw14|rw15|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|cpu/32 cores| 1 | 1 .0747300386 |
|cpu/32 cores| 2 | 5.50003290176 |5.07719647884 |
|cpu/32 cores| 4 | 2.65112388134 |2.85617160797 |2.91769945621 |4.67507433891 |
|cpu/32 cores| 12 | 1.08752143383 |0.980872988701 |0.96914434433 |0.923078894615 |1.05602443218 |1.03458142281 |0.973219037056 |1.51365494728 |0.923331022263 |0.926878452301 |1.0153144598 |0.993565559387 |
|cpu/32 cores| 16 | 0.757133960724  |0.789197564125 |0.794684410095 |0.81880402565 |0.787031531334 |0.828942537308 |0.880917549133 |0.864176988602 |0.851376414299 |0.916435003281 |0.917603969574 |1.01505613327 |0.994730472565 |1.22230505943 |1.27625381947 | 0.866029977798 |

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