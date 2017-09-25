# Setup

* We have launched a cluster of 16 machines using the cloudformation template. You can find the cloudformation template [here](https://github.com/anirudh2290/deeplearning-cfn/blob/master/cfn-template/deeplearning.template).
* Below we show experiments for different numbers of machines. The setup on each machine is one worker and server process. For example, if it is a single machine, it will have a single worker and server process running on it.
If it is two machines it will have a server and worker process running on each of the two machines. 
* The ami id used is the following: ami-153b1b70. This is an AMI built on top of the Deep Learning AMI. 
* The mxnet repo sits on EFS which is mounted on each of the machines(EC2 instances). 
* We run all the following experiments in the dist_async mode and measure the results. For every new experiment with a different dataset we have used a different CFN cluster. So we terminate a cluster and launch a new cluster after doing experiments for 1, 2, 4, 8, 12 and 16 machines for one dataset.

# Model and Experiment Details

* We are using the [sparse_end2end.py](https://github.com/apache/incubator-mxnet/blob/master/benchmark/python/sparse/sparse_end2end.py) for doing the benchmark. 
* The script contains a linear regression model with softmax output and uses SGD optimizer to update the weights. The input is CSR ndarray and the weight matrix is RSP. The operator used is dot(csr, rsp). We run the training for 10 epochs and measure the results. An example usage of the script is as follows : 

```
python <MXNET_DIR>/benchmark/python/sparse/sparse_end2end.py --output-dim 1024 --batch-size=32784 --dataset=avazu --enable-logging-for=0,1,2,3,4,5,6,7,8,9,10,11 --kvstore=dist_async --num-epoch=10
```

The above script should be launched with a launch.py script as follows : 

```
python <MXNET_DIR>/tools/launch.py -n 12 -H /opt/deeplearning/workers <ABOVE_COMMAND>
```

* The first script tells us to launch the sparse script for avazu dataset with output_dim which will be the number of columns for weight matrix as 1024, and the batch_size which will be the number of rows for the input matrix. 

* It also tells to enable logging for 0 -> 11 workers and run it in a distributed setting with kvstore dist_async mode.

* The second script tells us that you should launch the script with 12 workers and 12 server processes on the hosts mentioned in /opt/deeplearning/workers. Here are the contents of the hosts file for 12 workers:

```
deeplearning-worker0
deeplearning-worker1
deeplearning-worker2
deeplearning-worker3
deeplearning-worker4
deeplearning-worker5
deeplearning-worker6
deeplearning-worker7
deeplearning-worker8
deeplearning-worker9
deeplearning-worker10
deeplearning-worker11
```

* Therefore it will launch a server and worker process on each of the hosts. We are using a similar setup for all the experiments and thus each host which is participating in distributed training will have 1 worker and 1 server process.

* The commit id used for the experiment is 065adb3702c110af7b537799be3ec9c16c27a72b.

