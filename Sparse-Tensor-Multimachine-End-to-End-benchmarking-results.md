## Dataset

### avazu dataset (Dist sync mode)

#### batch_size = 8192, output_dim = 1024

| device | num_workers | batch_size | output_dim | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ---------- | ----------- | ----- | ---- |
| cpu/32 cores |1|46.97|1|
| cpu/32 cores |2|27.82|1.688353702|
| cpu/32 cores |4|16.12|2.913771712|
| cpu/32 cores |8|8.16|5.756127451|
| cpu/32 cores |12|11.21|4.190008921|
| cpu/32 cores |16|8.24|5.700242718|

#### batch_size = 32784, output_dim = 1024

| device | num_workers | batch_size | output_dim | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ---------- | ----------- | ----- | ---- |
| cpu/32 cores |1|16.2|1|
| cpu/32 cores |2|9.42|1.719745223|
| cpu/32 cores |4|5.24|3.091603053|
| cpu/32 cores |8|3.41|4.750733138|
| cpu/32 cores |12|2.75|5.890909091|
| cpu/32 cores |16|2.36|6.86440678|

#### batch_size = 8192, output_dim = 2048

| device | num_workers | batch_size | output_dim | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ---------- | ----------- | ----- | ---- |
| cpu/32 cores |1|83.72|1|
| cpu/32 cores |2|41.36|2.02417795|
| cpu/32 cores |4|21.73|3.85273815|
| cpu/32 cores |8|19.21|4.358146799|
| cpu/32 cores |12|15.05|5.562790698|
| cpu/32 cores |16|10.75|7.787906977|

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