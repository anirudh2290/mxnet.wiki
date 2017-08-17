## Dataset

### avazu dataset (Dist sync mode)

| device | num_workers | batch_size | output_dim | runtime (s) / epoch |
| ------ | ---------- | ---------- | ----------- | ----- |
| cpu/32 cores | 1 | 8192 | 1024 | 46.97 |
| cpu/32 cores | 2 | 8192 | 1024 | 27.82 |
| cpu/32 cores | 4 | 8192 | 1024 | 16.12 |
| cpu/32 cores | 8 | 8192 | 1024 | 8.16 | 
| cpu/32 cores | 12 | 8192 | 1024 | 11.21 |
| cpu/32 cores | 16 | 8192 | 1024 | 8.24 | 
| cpu/32 cores | 1 | 32784 | 1024 | 16.20 |
| cpu/32 cores | 2 | 32784 | 1024 | 9.42 |
| cpu/32 cores | 4 | 32784 | 1024 | 5.24 |
| cpu/32 cores | 8 | 32784 | 1024 | 3.41 |
| cpu/32 cores | 12 | 32784 | 1024 | 2.75 |
| cpu/32 cores | 16 | 32784 | 1024 | 2.36 |
| cpu/32 cores | 1 | 8192 | 2048 | 83.72 |
| cpu/32 cores | 2 | 8192 | 2048 | 41.36 |
| cpu/32 cores | 4 | 8192 | 2048 | 21.73 |
| cpu/32 cores | 8 | 8192 | 2048 | 19.21 |
| cpu/32 cores | 12 | 8192 | 2048 | 15.05 |
| cpu/32 cores | 16 | 8192 | 2048 | 10.75 |

### kdda dataset (Dist sync mode)

| device | num_workers | batch_size | output_dim | runtime (s) / epoch |
| ------ | ---------- | ---------- | ----------- | ----- |
| cpu/32 cores| 16 | 4096 | 8 | 5.03 |
| cpu/32 cores| 16 | 4096 | 32 | 7.07 |
| cpu/32 cores| 16 | 4096 | 64 | 10.13 |