## Running dynCluster on Amazon Linux AMI

This demo runs a toy example created based on [Kim, Liao, Imai (2018)](https://www.stevenliao.org/uploads/2/5/6/9/25699716/bigtrade.pdf). The smaller dataset in this example contains 4774 dyads trading 625 products in 5 separate years (1962, 1972, 1982, 1992, 2002).

1. Go to the directory where dynCluster was installed
```sh
cd ~/dynCluster-master/
```

2. Open R and load dynCluster
```sh
R
```
```R
library(dynCluster)
```

3. There are two R functions that wrap and call C++ functions:
 + `mainZTM` calls `mainRcpp` from the directory that contains the `config.txt`
```R
mainZTM("./example", comeBack=TRUE)
```
 + `testExample` is a test function that runs the toy example
```R
ptm <- proc.time() # start the clock
testExample("./example", nThreads = 4, comeBack = TRUE)
proc.time() - ptm # Stop the clock (117.269 seconds)
```
 + Adjust `config.txt`as needed
    - Set the number of clusters (*Z*)
    - Set names of input files (*file*)
    - Increase number of CPU cores (*threads*)
    - Increase max number of iterations (*MAXITER*)

4. Download results from dynCluster for further analyses
```sh
scp -i ~/Dropbox/aws/KEY.pem -r ec2-user@ec2...compute.amazonaws.com:~/dynCluster-master/example ~/Dropbox/aws/output/
```