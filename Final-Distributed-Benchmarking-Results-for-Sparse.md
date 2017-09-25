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

# Results

## avazu, batch_size: 32784, output_dim: 1024

|NUM_MACHINES|SLOWEST RUNTIME AMONG WORKER|SPEEDUP|WORKER0|WORKER1|WORKER2|WORKER3|WORKER4|WORKER5|WORKER6|WORKER7|WORKER8|WORKER9|WORKER10|WORKER11|WORKER12|WORKER13|WORKER14|WORKER15|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1|287.2880573|1|287.2880573||||||||||||||||
|2|174.1945976|1.649236321|171.6125228|174.1945976|||||||||||||||
|4|89.76220971|3.200545733|89.7212379|89.76220971|89.15910661|88.05660012|||||||||||||
|8|55.76332435|5.151917692|42.84291658|55.76332435|42.58375612|43.24533948|44.04461628|41.84724376|43.5917654|41.57216197|||||||||
|16|32.00695248|8.975801663|22.85826961|21.71531868|23.15168015|23.01040534|22.99628973|22.96320085|22.58721086|23.12547255|23.48303775|32.00695248|22.98324096|22.46027581|22.49633149|22.81446465|27.68898551|23.36792783|

## criteo, batch_size: 4096, output_dim: 32

|NUM_MACHINES|SLOWEST RUNTIME AMONG WORKERS|SPEEDUP|WORKER0|WORKER1|WORKER2|WORKER3|WORKER4|WORKER5|WORKER6|WORKER7|WORKER8|WORKER9|WORKER10|WORKER11|WORKER12|WORKER13|WORKER14|WORKER15|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1|384.3754199|1|384.3754199||||||||||||||||
|2|194.6392522|1.974809375|194.6392522|91.39418662|||||||||||||||
|4|97.01152878|3.962162278|97.01152878|48.30433571|49.19391699|46.59265418|||||||||||||
|8|50.46498272|7.616675944|50.46498272|28.49681914|28.13034017|27.34848914|28.01779602|27.53794186|26.41071413|27.31530266|||||||||
|16|26.2639277|14.63510806|26.2639277|24.0557065|18.17603383|17.68252249|18.55909724|16.96816854|17.80167034|18.59786413|17.63634326|17.4475543|16.60023046|17.72815506|16.31421401|18.8187207|17.20014038|17.52771547|

## kdda, batch_size: 4096, output_dim: 8

|NUM_MACHINES|SLOWEST.RUNTIME AMONG WORKERS|SPEEDUP|WORKER0|WORKER1|WORKER2|WORKER3|WORKER4|WORKER5|WORKER6|WORKER7|WORKER8|WORKER9|WORKER10|WORKER11|WORKER12|WORKER13|WORKER14|WORKER15|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1|322.3493165|1|322.3493165||||||||||||||||
|2|152.2661681|2.117012075|152.2661681|56.0047285|||||||||||||||
|4|78.78860804|4.091318841|78.78860804|31.11844766|29.74631359|30.14538327|||||||||||||
|8|38.6655634|8.336858128|38.6655634|17.77295431|16.99732262|17.93868786|17.35414038|16.68588871|17.0220588|16.74347107|||||||||
|16|20.69872398|15.57339075|20.69872398|16.74933181|11.99427773|12.32047569|12.54608685|12.17584972|12.66074888|12.0352035|11.99997986|11.96278872|11.72612387|11.86328058|12.02945746|11.76552521|11.72321774|12.07822296|