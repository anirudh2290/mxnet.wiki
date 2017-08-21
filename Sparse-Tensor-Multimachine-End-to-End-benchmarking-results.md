## Dataset

### avazu dataset (Dist sync mode)

#### batch_size = 8192, output_dim = 1024

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
| cpu/32 cores |1|46.97|1|
| cpu/32 cores |2|27.82|1.688353702|
| cpu/32 cores |4|16.12|2.913771712|
| cpu/32 cores |8|8.16|5.756127451|
| cpu/32 cores |12|11.21|4.190008921|
| cpu/32 cores |16|8.24|5.700242718|

#### batch_size = 32784, output_dim = 1024

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
| cpu/32 cores |1|16.2|1|
| cpu/32 cores |2|9.42|1.719745223|
| cpu/32 cores |4|5.24|3.091603053|
| cpu/32 cores |8|3.41|4.750733138|
| cpu/32 cores |12|2.75|5.890909091|
| cpu/32 cores |16|2.36|6.86440678|

#### batch_size = 8192, output_dim = 2048

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
| cpu/32 cores |1|83.72|1|
| cpu/32 cores |2|41.36|2.02417795|
| cpu/32 cores |4|21.73|3.85273815|
| cpu/32 cores |8|19.21|4.358146799|
| cpu/32 cores |12|15.05|5.562790698|
| cpu/32 cores |16|10.75|7.787906977|


### avazu dataset (Dist async mode)

#### batch_size = 32784, output_dim = 1024

| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
| cpu/32 cores| 1 |17.3528699875 | 1 |
| cpu/32 cores| 2 |8.03037190437 | 2.16 | 
| cpu/32 cores| 4 |4.0869781971 | 4.24 |
| cpu/32 cores| 8 |2.23248100281 | 7.77 |
| cpu/32 cores| 12 |1.43042182922 | 12.13 |
| cpu/32 cores| 16 |1.11395311356 | 15.58 |


### kdda dataset (Dist sync mode)

#### batch_size = 4096, output_dim = 8
| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 23.5931470394|1.00|
|cpu/32 cores| 2 |  8.7604238987|2.69|
|cpu/32 cores| 4 | 7.61517596245|3.10|
|cpu/32 cores| 8 | 5.20316696167|4.53|
|cpu/32 cores| 12 | 5.07213902473|4.65|
|cpu/32 cores| 16 | 5.54496502876|4.25|

#### batch_size = 4096, output_dim = 32
| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 33.8830139637|1.00|
|cpu/32 cores| 2 | 12.3975689411|2.73|
|cpu/32 cores| 4 | 11.8946230412|2.85|
|cpu/32 cores| 8 | 8.35099387169|4.06|
|cpu/32 cores| 12 | 6.86514496803|4.94|
|cpu/32 cores| 16 | 7.24029898643|4.68|

#### batch_size = 4096, output_dim = 64
| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 51.6109471321|1.00|
|cpu/32 cores| 2 | 21.5018048286|2.40|
|cpu/32 cores| 4 | 16.3039829731|3.17|
|cpu/32 cores| 8 | 11.3192720413|4.56|
|cpu/32 cores| 12 | 10.2099239826|5.05|
|cpu/32 cores| 16 | 10.3961889744|4.96|

#### batch_size = 16384, output_dim = 32
| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 7.44495201111|1.00|
|cpu/32 cores| 2 | 8.82465386391|0.84|
|cpu/32 cores| 4 | 4.46413302422|1.67|
|cpu/32 cores| 8 | 4.52530884743|1.65|
|cpu/32 cores| 12 | 5.38699698448|1.38|
|cpu/32 cores| 16 | 4.20535302162|1.77|

#### batch_size = 32768, output_dim = 32
| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
|cpu/32 cores| 1 | 6.35808181763|1.00|
|cpu/32 cores| 2 | 5.60388302803|1.13|
|cpu/32 cores| 4 | 5.15187907219|1.23|
|cpu/32 cores| 8 | 3.91412210464|1.62|
|cpu/32 cores| 12 | 7.68438100815|0.83|
|cpu/32 cores| 16 | 5.63936805725|1.13|

### Criteo dataset (Dist sync mode)

#### batch_size = 16384, output_dim = 8
| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
cpu/32 cores| 1 | 2.32318115234 | 1.00 |
cpu/32 cores| 2 | 2.11369204521 | 1.10 |
cpu/32 cores| 4 | 1.92740702629 | 1.21 |
cpu/32 cores| 8 | 2.91674613953 | 0.80 |
cpu/32 cores| 12 | 3.62014889717 | 0.64 |
cpu/32 cores| 16 | 1.57882404327 | 1.47 |

#### batch_size = 16384, output_dim = 32
| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
cpu/32 cores| 1 | 3.02377891541 | 1 |
cpu/32 cores| 2 | 2.54083609581 | 1.19  |
cpu/32 cores| 4 | 3.65200901031 | 0.82 |
cpu/32 cores| 8 | 3.04165101051 | 0.99  |
cpu/32 cores| 12 | 9.19976615906 | 0.33 |
cpu/32 cores| 16 | 6.93858098984 | 0.43 |

#### batch_size = 16384, output_dim = 64
| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
cpu/32 cores| 1 | 4.06978201866 | 1 |
cpu/32 cores| 2 | 3.58673596382 | 1.13 |
cpu/32 cores| 4 | 14.6646280289 | 0.28 |
cpu/32 cores| 8 | 2.45361685753 | 1.66 |
cpu/32 cores| 12 | 15.3352570534 | 0.26 |
cpu/32 cores| 16 | 13.1586990356 | 0.31 |

#### batch_size = 32784, output_dim = 32
| device | num_workers | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ----- | ---- |
cpu/32 cores| 1 | 3.08682513237 | 1 |
cpu/32 cores| 2 | 3.15191912651 | 0.97 |
cpu/32 cores| 4 | 7.79237604141 | 0.40 |
cpu/32 cores| 8 | 1.97372293472 | 1.56 |