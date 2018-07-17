Welcome to the dynCluster (Dynamic Clustering Algorithm) wiki!

This wiki demonstrates how to install and run dynCluster on [Amazon Linux AMI](http://aws.amazon.com/amazon-linux-ami/). For more details on the algorithm, see [Kim, Liao, Imai (2018)](https://www.stevenliao.org/uploads/2/5/6/9/25699716/bigtrade.pdf).

Dependencies of this package:

    * boost/1.55.0
    * openmpi
    * Rcpp

## Installing dynCluster on Amazon Linux AMI

1. Create an [Amazon AWS account](https://aws.amazon.com/)

   ![](https://www.dropbox.com/s/q7fobqk8xgzut5e/main.png?raw=1)


2. Launch an Amazon Machine Image (AMI) Instance

   ![](https://www.dropbox.com/s/hx2zkz6qiciqh2d/launch-instance.png?raw=1)


3. Choose instance type *Amazon Linux AMI*

   ![](https://www.dropbox.com/s/xaptww2366mwn2u/choose-instance.png?raw=1)


4. Choose instance with sufficient CPU, memory, storage, etc., depending on the size of your dataset

   ![](https://www.dropbox.com/s/mmgmwpc03d825zc/choose-spec.png?raw=1)


5. Create and download the key to connect to your instance 

   ![](https://www.dropbox.com/s/0wws2uyc706ho2u/key.png?raw=1)


6. Once your instance is up and running, select the instance and click on *Actions* to get connection information

   ![](https://www.dropbox.com/s/bzurejrsdup6sr9/connect-instance.png?raw=1)

   ![](https://www.dropbox.com/s/3x2jm9d85r1otym/connect-info.png?raw=1)


7. Log in AMI from your local terminal with assigned key (e.g., `~/PATH/KEY.pem`) and the instance's public DNS (`ec2-user@ec2...compute.amazonaws.com`)

   ![](https://www.dropbox.com/s/qfugasoxibe9v90/login.png?raw=1)

   ```sh
   cd ~/Dropbox/aws/keys/
   chmod 400 tutorial.pem
   ssh -i tutorial.pem ec2-user@ec2...compute.amazonaws.com
   ```

8. Update and install dependencies
   ```sh
   sudo yum update
   sudo yum -y install make gcc-c++ openmpi-2.1.1 R-3.4.1
   ```

9. Download the [dynCluster](https://github.com/kosukeimai/dynCluster/archive/master.zip) package and [boost/1.55.0](http://sourceforge.net/projects/boost/files/boost/1.55.0/boost_1_55_0.tar.bz2)

10. Transfer downloaded files from local to AMI
   ```sh
   scp -i tutorial.pem ~/Dropbox/aws/dynCluster-master.zip ec2-user@ec2...compute.amazonaws.com:~
   scp -i tutorial.pem ~/Dropbox/aws/boost_1_55_0.tar.bz2  ec2-user@ec2...compute.amazonaws.com:~
   ```

11. Unzip dynCluster
   ```sh
   unzip dynCluster-master.zip
   rm dynCluster-master.zip
   ```

12. Un-tar and build Boost
   ```sh
   JOBS=`grep -c ^processor /proc/cpuinfo`
   export BOOST_VERSION="1_55_0"
   tar xf boost_${BOOST_VERSION}.tar.bz2
   cd boost_${BOOST_VERSION}
   ./bootstrap.sh
   ./b2 -d1 -j${JOBS} --with-thread --with-filesystem --with-python --with-regex -sHAVE_ICU=1 --with-program_options --with-system link=shared release toolset=gcc stage
   sudo ./b2 -j${JOBS} --with-thread --with-filesystem --with-python --with-regex -sHAVE_ICU=1 --with-program_options --with-system toolset=gcc link=shared release install
   cd ../
   ```

13. Set up support for libraries installed in /usr/local/lib
   ```sh
   sudo bash -c "echo '/usr/local/lib' > /etc/ld.so.conf.d/boost.conf"
   sudo ldconfig
   ```

14. Install R packages
   ```sh
   R
   ```    
   ```R    
   dir.create(Sys.getenv("R_LIBS_USER"), showWarnings = FALSE, recursive = TRUE)
   install.packages(c("Rcpp", "knitr"), Sys.getenv("R_LIBS_USER"), repos = "http://cran.case.edu" )
   ```
   ```sh
   q()
   ```

15. Build dynCluster package
   ```sh
   cd ~/dynCluster-master/
   R CMD build .
   R CMD check .
   R CMD check --as-cran .
   R CMD INSTALL .
   ```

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