## Dataset

### avazu dataset (Dist sync mode)

| device | num_workers | batch_size | output_dim | runtime (s) / epoch |Speedup(over 1 num_worker)|
| ------ | ---------- | ---------- | ----------- | ----- | ---- |
| cpu/32 cores |1|8192|1024|46.97|1|
| cpu/32 cores |2|8192|1024|27.82|1.688353702|
| cpu/32 cores |4|8192|1024|16.12|2.913771712|
| cpu/32 cores |8|8192|1024|8.16|5.756127451|
| cpu/32 cores |12|8192|1024|11.21|4.190008921|
| cpu/32 cores |16|8192|1024|8.24|5.700242718|
| cpu/32 cores |1|32784|1024|16.2|1|
| cpu/32 cores |2|32784|1024|9.42|1.719745223|
| cpu/32 cores |4|32784|1024|5.24|3.091603053|
| cpu/32 cores |8|32784|1024|3.41|4.750733138|
| cpu/32 cores |12|32784|1024|2.75|5.890909091|
| cpu/32 cores |16|32784|1024|2.36|6.86440678|
| cpu/32 cores |1|8192|2048|83.72|1|
| cpu/32 cores |2|8192|2048|41.36|2.02417795|
| cpu/32 cores |4|8192|2048|21.73|3.85273815|
| cpu/32 cores |8|8192|2048|19.21|4.358146799|
| cpu/32 cores |12|8192|2048|15.05|5.562790698|
| cpu/32 cores |16|8192|2048|10.75|7.787906977|

### avazu dataset (Dist async mode)

| device | num_workers | batch_size | output_dim | runtime (s) / epoch |
| ------ | ---------- | ---------- | ----------- | ----- |
| cpu/32 cores| 1 | 8192 | 1024 | 52.66 |
| cpu/32 cores| 2 | 8192 | 1024 | 19.40 |
| cpu/32 cores| 4 | 8192 | 1024 | 10.82 |
| cpu/32 cores| 8 | 8192 | 1024 | 5.03 |
| cpu/32 cores| 12 | 8192 | 1024 | 4.52 |
| cpu/32 cores| 16 | 8192 | 1024 | 2.65 |
| cpu/32 cores| 1 | 32784 | 1024 | 17.37 |
| cpu/32 cores| 2 | 32784 | 1024 | 8.31 |
| cpu/32 cores| 4 | 32784 | 1024 | 4.49 |
| cpu/32 cores| 8 | 32784 | 1024 | 2.22 |
| cpu/32 cores| 12 | 32784 | 1024 | 1.33 |
| cpu/32 cores| 16 | 32784 | 1024 | 1.25 |
| cpu/32 cores| 1 | 8192 | 2048 | 78.25 |
| cpu/32 cores| 2 | 8192 | 2048 | 35.16 |
| cpu/32 cores| 4 | 8192 | 2048 | 18.01 |
| cpu/32 cores| 8 | 8192 | 2048 | 9.65 |
| cpu/32 cores| 12 | 8192 | 2048 | 6.40 |

### kdda dataset (Dist sync mode)

| device | num_workers | batch_size | output_dim | runtime (s) / epoch |
| ------ | ---------- | ---------- | ----------- | ----- |
| cpu/32 cores| 16 | 4096 | 8 | 5.03 |
| cpu/32 cores| 16 | 4096 | 32 | 7.07 |
| cpu/32 cores| 16 | 4096 | 64 | 10.13 |