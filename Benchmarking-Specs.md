## Terminology

dataset_name:
param1 = [a1*, a2, a3]
param2 = [b1*, b2, b3]

means the following set of configurations(param1, param2):
a1, b1
a1, b2
a1, b3
a1, b1
a2, b1
a3, b1

## Dot Benchmarking Specification

### Real dataset

benchmark operator dot(csr, dns), dot(csr.T, dns), dot(csr, rsp) with real world dataset

IO: IO cost should be ignored. For dense operator, use LibSVMIterator to sample 5 batches from file (This can be reduced to a single batch if needed), use cast_storage to convert all input data into dense format, and wait for all cast_storage to complete before executing the dot operator.

avazu:

output dim = [1, 1k*, 2k]

batch size = [128*, 256]

kdda:

output dim = [1, 8, 32*]

batch size = [64*]
 

criteo:

output dim = [1, 8, 16, 32*, 64]

batch size = [64, 128*]


### Synthetic Dataset

Need to do for all distributions

distribution = [uniform, non-uniform]

density(%) = [0.1, 0.5, 1*, 2, 5, 10, 20, 50, 65]

feature dim1 = [1M*]

out_dim1 = [256, 1k*]

feature dim2 = [8M, 16M*]

out_dim2 = [1, 32*]

batch size = [64, 128*]

## Multi Machine End to End Benchmarking Specification

avazu:
output dim = [1k*, 2k]
batch size = [8k*, 32k]

criteo:
output dim = [8, 32*, 64]
batch size = [16k*, 32k]

kdda:

output dim = [8, 32*, 64]
batch size = [4k*, 16k, 32k]


