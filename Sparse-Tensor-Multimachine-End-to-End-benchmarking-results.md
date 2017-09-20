# Setup

* 1 Master, 16 Workers Cluster Launched using CFN Template and EFS
* Instance type: c4.8xlarge
* AMI Used: ami-153b1b70 (Amazon Linux AMI)

# Terminology

* Average runtime/worker: This is equal to (Average cost per epoch for each worker / Total Workers)
* rwi: Average cost per epoch for worker i
* Average runtime for a worker: Average cost per epoch for that worker

# Summary

* The final results are provided [here](https://github.com/anirudh2290/mxnet/wiki/Sparse-Tensor-Multimachine-End-to-End-benchmarking-Phase-3#end-to-end-benchmarking-before-parallel-memcopy). The conclusion is that for sparse distributed training on real world datasets, dist_async scales much better than dist_sync. 

* We get speedup of 13.28 for kdda, 13.23 for avazu and 8.74 for criteo for 16 workers. We get speedup of 13.25 for kdda, 13.79 for avazu and 8.88 for criteo for 16 workers. (speedup here means speedup averaged over three seperate runs)

* We tried to parallelize in memory buffer copies on the server and worker side but our experiments show that the changes didn't give us a performance gain.  You can find the results of experiments related to parallel in memory copy [here](https://github.com/anirudh2290/mxnet/wiki/Sparse-Tensor-Multimachine-End-to-End-benchmarking-Phase-3).
* We also noticed that there is a variance among different runs for our runtime and speedup. You can find the mean, median and variance for our speedup [here](https://github.com/anirudh2290/mxnet/wiki/Speedup---Mean,-Median-and-Variance). 

For additional information on each of the phases, please see below:

* [Phase1](https://github.com/anirudh2290/mxnet/wiki/Sparse-Tensor-Multimachine-End-to-End-benchmarking---Phase-1)
* [Phase2](https://github.com/anirudh2290/mxnet/wiki/Sparse-Tensor-Multimachine-End-to-End-benchmarking-Phase-2)
* [Phase3](https://github.com/anirudh2290/mxnet/wiki/Sparse-Tensor-Multimachine-End-to-End-benchmarking-Phase-3)

# Experiment Details

The experiment is a single layer linear regression model with softmax output. This is the script that we are running : https://github.com/apache/incubator-mxnet/blob/master/benchmark/python/sparse/sparse_end2end.py 