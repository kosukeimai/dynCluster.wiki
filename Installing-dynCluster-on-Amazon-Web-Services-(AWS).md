1. Create an [Amazon AWS account](https://aws.amazon.com/).

   ![](https://www.dropbox.com/s/q7fobqk8xgzut5e/main.png?raw=1)


2. Once you are signed in, launch an Instance.

   ![](https://www.dropbox.com/s/hx2zkz6qiciqh2d/launch-instance.png?raw=1)


3. Choose instance type *Amazon Linux AMI*.

   ![](https://www.dropbox.com/s/xaptww2366mwn2u/choose-instance.png?raw=1)


4. Choose instance with sufficient CPU, memory, storage, etc., depending on the size of your dataset.

   ![](https://www.dropbox.com/s/mmgmwpc03d825zc/choose-spec.png?raw=1)


5. Create and download the key to connect to your instance.

   ![](https://www.dropbox.com/s/0wws2uyc706ho2u/key.png?raw=1)


6. Once your instance is up and running, select the instance and click on *Actions* to get connection information.

   ![](https://www.dropbox.com/s/bzurejrsdup6sr9/connect-instance.png?raw=1)

   ![](https://www.dropbox.com/s/3x2jm9d85r1otym/connect-info.png?raw=1)


7. From your local terminal, connect to your instance using your assigned key (e.g., `~/PATH/KEY.pem`, depending on where it's saved) and the instance's public DNS (`ec2-user@ec2...compute.amazonaws.com`) listed above.
   ```sh
   cd ~/Dropbox/aws/keys/
   chmod 400 tutorial.pem
   ssh -i tutorial.pem ec2-user@ec2...compute.amazonaws.com
   ```

   ![](https://www.dropbox.com/s/qfugasoxibe9v90/login.png?raw=1)


8. Update and install dependencies on your instance.
   ```sh
   sudo yum update
   sudo yum -y install make gcc-c++ openmpi-2.1.1 R-3.4.1
   ```
   ![](https://www.dropbox.com/s/y1d3m64boo6ozrc/sudo-yum-update.png?raw=1)


9. Locally download the [dynCluster](https://github.com/kosukeimai/dynCluster/archive/master.zip) package and [boost/1.55.0](http://sourceforge.net/projects/boost/files/boost/1.55.0/boost_1_55_0.tar.bz2) and transfer them to your instance. In this example, the packages are saved locally to `~/Dropbox/aws/` and transferred to `~/` on the instance.
   ```sh
   scp -i tutorial.pem ~/Dropbox/aws/dynCluster-master.zip ec2-user@ec2...compute.amazonaws.com:~
   scp -i tutorial.pem ~/Dropbox/aws/boost_1_55_0.tar.bz2  ec2-user@ec2...compute.amazonaws.com:~
   ```

10. Unzip dynCluster on the instance.
    ```sh
    unzip dynCluster-master.zip
    rm dynCluster-master.zip
    ```

11. Un-tar and build Boost on the instance.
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


12. Set up support for libraries installed in ``/usr/local/lib``
    ```sh
    sudo bash -c "echo '/usr/local/lib' > /etc/ld.so.conf.d/boost.conf"
    sudo ldconfig
    ```


13. Install R packages that dynCluster depends on.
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


14. Finally, build the dynCluster package.
    ```sh
    cd ~/dynCluster-master/
    R CMD build .
    R CMD check .
    R CMD check --as-cran .
    R CMD INSTALL .
    ```