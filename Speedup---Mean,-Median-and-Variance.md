# Summary

* commit: 065adb3702c110af7b537799be3ec9c16c27a72b
* Here are the details of the experiment: https://github.com/apache/incubator-mxnet/blob/master/benchmark/python/sparse/sparse_end2end.py

As you can observe from the data there is a lot of variance in speedup as we go to 12 and 16 machines. Also this data only depicts variance from 3 runs and we see more variance in speedups of criteo and kdda in practice.


## avazu

* batch_size = 32784, output_dim = 1024, num_epochs = 10, after parallel memcopy
* Speedup here is average runtime/worker speedup. So speedup for 2 workers is average runtime per worker for 2 workers / average runtime per worker for 1 worker

|NUM_WORKERS|RUN1(SPEEDUP)|RUN2(SPEEDUP)|RUN3(SPEEDUP)|MEAN OF RUNS|MEDIAN OF RUNS|VARIANCE OF RUNS|
|---|---|---|---|---|---|---|
|1|1|1|1|1|1|0|
|2|2.374478581|2.190074547|2.3808|2.315117709|2.374478581|0.011736834|
|4|5.30184352|4.317303555|5.025776293|4.881641123|5.025776293|0.257910946|
|8|10.18530559|9.083827586|9.68964216|9.652925112|9.68964216|0.304324555|
|12|12.1313616|7.519007947|11.6971815|10.44918368|11.6971815|6.48657547|
|16|14.12145147|11.7985816|13.79137636|13.23713648|13.79137636|1.579317494|

## kdda

* batch_size = 4096, output_dim = 8, num_epochs = 10, after parallel memcopy

|NUM_WORKERS|RUN1(SPEEDUP)|RUN2(SPEEDUP)|RUN3(SPEEDUP)|MEAN OF RUNS|MEDIAN OF RUNS|VARIANCE OF RUNS|
|---|---|---|---|---|---|---|
|1|1|1|1|1|1|0|
|2|2.13489875|2.039834031|2.324473454|2.166402078|2.13489875|0.020999245|
|4|4.151423669|3.890999532|4.349557276|4.130660159|4.151423669|0.052892144|
|8|7.900628712|8.246592729|8.450383812|8.199201751|8.246592729|0.077242096|
|12|11.36464522|11.25263839|11.77819756|11.46516039|11.36464522|0.076630585|
|16|12.48697509|13.25883681|14.0967599|13.28085727|13.25883681|0.648215459|

## criteo

* batch_size = 4096, output_dim = 32, num_epochs = 10, after parallel memcopy

|NUM_WORKERS|RUN1(SPEEDUP)|RUN2(SPEEDUP)|RUN3(SPEEDUP)|MEAN OF RUNS|MEDIAN OF RUNS|VARIANCE OF RUNS|
|---|---|---|---|---|---|---|
|1|1|1|1|1|1|0|
|2|2.315092208|2.144489125|2.19803845|2.219206594|2.19803845|0.007612421|
|4|4.634324727|4.291302172|3.992852601|4.306159833|4.291302172|0.103037185|
|8|9.15773727|7.999710551|8.045239129|8.40089565|8.045239129|0.430125141|
|12|8.813695252|8.2083532|8.22330561|8.415118021|8.22330561|0.119203751|
|16|9.012149119|8.887089298|8.33272719|8.743988536|8.887089298|0.130761911|

## Single worker , No kvstore, stdev over multiple runs, c4.8xlarge, kdda, batch_size: 4096, output_dim: 8
* commit: 065adb3702c110af7b537799be3ec9c16c27a72b
* ami_id: ami-153b1b70
* All the data in the table is in seconds

|METRIC|MEAN|MEDIAN|STDEV|run1|run2|run3|run4|run5|run6|run7|run8|run9|run10|run11|run12|run13|run14|run15|run16|run17|run18|run19|run20|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|total_cost|100.0720708|101.6203485|10.00039865|100.698359|90.13281894|112.0152731|116.8962829|98.51696706|102.447268|109.269248|89.34572697|87.14867783|104.248729|87.9262619|82.6340971|100.7934289|111.677592|111.629137|86.59447598|105.858829|95.89707994|104.7344718|102.976691|
|average_cost_per_epoch|10.00720708|10.16203485|1.000039865|10.0698359|9.013281894|11.20152731|11.68962829|9.851696706|10.2447268|10.9269248|8.934572697|8.714867783|10.4248729|8.79262619|8.26340971|10.07934289|11.1677592|11.1629137|8.659447598|10.5858829|9.589707994|10.47344718|10.2976691|

### Histogram plotted over normal distribution
![distribution_histogram](https://user-images.githubusercontent.com/1522319/30569838-0505397c-9c92-11e7-912c-034438ca0194.png)

### CPU Utilization - 5 minute metrics
![cloudwatch_cpu_utilization](https://user-images.githubusercontent.com/1522319/30569841-0c4e3666-9c92-11e7-925e-88d3a318d1fa.png)

## Single worker , No kvstore, stdev over multiple runs, p2.16xlarge, kdda, batch_size: 4096, output_dim: 8
* commit: 065adb3702c110af7b537799be3ec9c16c27a72b
* ami_id: ami-153b1b70
* All the data in the table is in seconds

|METRIC|MEAN|MEDIAN|STDEV|run1|run2|run3|run4|run5|run6|run7|run8|run9|run10|run11|run12|run13|run14|run15|run16|run17|run18|run19|run20|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|total_cost|103.7148788|102.4252745|8.961780197|99.60676599|109.434798|101.88309|120.3567121|107.6525559|108.2563069|116.9756589|111.462631|97.47674894|115.879812|97.04634619|99.36736608|103.8994899|93.96103001|96.05171013|102.967459|114.926224|93.58646989|93.31584692|90.19055486|
|average_cost_per_epoch|10.37148788|10.24252745|0.89617802|9.960676599|10.9434798|10.188309|12.03567121|10.76525559|10.82563069|11.69756589|11.1462631|9.747674894|11.5879812|9.704634619|9.936736608|10.38994899|9.396103001|9.605171013|10.2967459|11.4926224|9.358646989|9.331584692|9.019055486|

### Histogram plotted over normal distribution

![distribution_histogram_p2](https://user-images.githubusercontent.com/1522319/30617903-0c8c47c4-9d4d-11e7-8b52-b0df7b677405.png)

## Single worker , No kvstore, stdev over multiple runs, p2.16xlarge - dummy iterator, kdda, batch_size: 4096, output_dim: 8
* commit: 065adb3702c110af7b537799be3ec9c16c27a72b
* ami_id: ami-153b1b70
* All the data in the table is in seconds

|METRIC|MEAN|MEDIAN|STDEV|run1|run2|run3|run4|run5|run6|run7|run8|run9|run10|run11|run12|run13|run14|run15|run16|run17|run18|run19|run20|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|total_cost|99.87567384|100.057444|7.806471846|99.4253149|88.33277392|93.4163661|105.181865|100.047286|100.150898|93.66345716|98.40615606|90.87289882|106.6004598|94.652004|117.431041|100.0676019|107.7228179|103.033324|107.104408|90.00606108|107.947479|88.19029307|105.2609711|
|average_cost_per_epoch|9.987567384|10.0057444|0.780647185|9.94253149|8.833277392|9.34163661|10.5181865|10.0047286|10.0150898|9.366345716|9.840615606|9.087289882|10.66004598|9.4652004|11.7431041|10.00676019|10.77228179|10.3033324|10.7104408|9.000606108|10.7947479|8.819029307|10.52609711|

### Histogram plotted over normal distribution

![distribution_histogram_p2_dummy](https://user-images.githubusercontent.com/1522319/30618931-890b9ecc-9d51-11e7-8350-3d65f65a3df1.png)

## Multiple Machine Distributed Training, Network In and Out Bytes
* commit: 065adb3702c110af7b537799be3ec9c16c27a72b
* ami_id: ami-153b1b70

![networkinandoutbytes](https://user-images.githubusercontent.com/1522319/30607226-20b650e2-9d29-11e7-8a12-2b48039db744.png)

