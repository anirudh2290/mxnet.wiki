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


### avazu dataset (Dist async mode)

| device | num_workers | batch_size | output_dim | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ---------- | ----------- | ----- | ---- |
| cpu/32 cores| 1 | 32784 | 1024 | 17.3528699875 | 1 |
| cpu/32 cores| 2 | 32784 | 1024 | 8.03037190437 | 2.16 | 
| cpu/32 cores| 4 | 32784 | 1024 | 4.0869781971 | 4.24 |
| cpu/32 cores| 8 | 32784 | 1024 | 2.23248100281 | 7.77 |
| cpu/32 cores| 12 | 32784 | 1024 | 1.43042182922 | 12.13 |
| cpu/32 cores| 16 | 32784 | 1024 | 1.11395311356 | 15.58 |

### kdda dataset (Dist sync mode)

| device | num_workers | batch_size | output_dim | runtime (s) / epoch |
| ------ | ---------- | ---------- | ----------- | ----- |
| cpu/32 cores| 16 | 4096 | 8 | 5.03 |
| cpu/32 cores| 16 | 4096 | 32 | 7.07 |
| cpu/32 cores| 16 | 4096 | 64 | 10.13 |