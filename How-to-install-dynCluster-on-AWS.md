### Dependencies of This Package:

    * boost (1.55.0)
    * openmpi (2.1.1)
    * R (>= 3.0, imports: dplyr, knitr, purrr, Rcpp, stats, tidyr, utils)

### Step-by-Step Installation Instructions: 
1. Create an [Amazon AWS account](https://aws.amazon.com/).

   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/main.png)


2. Once you are signed in, launch an Instance.

   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/launch-instance.png)


3. Choose instance type *Amazon Linux AMI 2018.03.0*.

   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/choose-instance.png)


4. Choose instance with sufficient CPU, memory, storage, etc., depending on the size of your dataset.

   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/choose-spec.png)


5. Configure Security Group to allow future access to RStudio Server, Shiny, wget, etc. Add two new rules: "Custom TCP" | Port Range "8787" | Source "Anywhere" and "Custom TCP" | Port Range "2828" | Source "Anywhere"

   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/configure-security.png)


6. Create and download the key to connect to your instance.

   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/key.png)


7. Once your instance is up and running, select the instance and click on *Actions* to get connection information.

   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/connect-instance.png)

   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/connect-info.png)


8. From your local terminal, connect to your instance using your assigned key (e.g., `~/PATH/KEY.pem`, depending on where it's saved) and the instance's public DNS (`ec2-user@ec2...compute.amazonaws.com`) listed above.
   ```sh
   cd ~/Dropbox/aws/keys/
   chmod 400 tutorial.pem
   ssh -i tutorial.pem ec2-user@ec2...compute.amazonaws.com
   ```

   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/login.png)


9. Update and install dependencies on your instance.
   ```sh
   sudo yum update
   ```
   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/sudo-yum-update.png)

   ```sh
   sudo yum -y install make gcc-c++ openmpi-2.1.1 openssl-devel libxml2-devel curl-devel R-3.4.1
   ```
   ![](https://github.com/kosukeimai/dynCluster/blob/master/images/install-openmpi.png)


10. Download the [dynCluster](https://github.com/kosukeimai/dynCluster/archive/master.zip) package and [boost/1.55.0](http://sourceforge.net/projects/boost/files/boost/1.55.0/boost_1_55_0.tar.bz2) to your local computer.


11. Open a separate terminal and transfer the downloaded packages to your instance. In this example, the packages were downloaded to `~/Dropbox/aws/` and transferred to `~/` on the instance.
    ```sh
    scp -i tutorial.pem ~/Dropbox/aws/dynCluster-master.zip ec2-user@ec2...compute.amazonaws.com:~
    scp -i tutorial.pem ~/Dropbox/aws/boost_1_55_0.tar.bz2  ec2-user@ec2...compute.amazonaws.com:~
    ```
    ![](https://github.com/kosukeimai/dynCluster/blob/master/images/transfer-packages.png)


12. Un-tar and build Boost on your instance.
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
    ![](https://github.com/kosukeimai/dynCluster/blob/master/images/untar.png)


13. Set up support for libraries installed in `/usr/local/lib`
    ```sh
    sudo bash -c "echo '/usr/local/lib' > /etc/ld.so.conf.d/boost.conf"
    sudo ldconfig
    ```
    ![](https://github.com/kosukeimai/dynCluster/blob/master/images/set-library-support.png)


14. Open R, and install R packages that dynCluster depends on.
    ```sh
    R
    ```    
    ```R    
    dir.create(Sys.getenv("R_LIBS_USER"), showWarnings = FALSE, recursive = TRUE)
    install.packages(c("dplyr", "knitr", "purrr", "Rcpp", "tidyr"), Sys.getenv("R_LIBS_USER"), repos = "http://cran.case.edu")
    ```
    ```sh
    q()
    ```
    ![](https://github.com/kosukeimai/dynCluster/blob/master/images/set-R.png)


15. Unzip dynCluster on your instance.
    ```sh
    unzip dynCluster-master.zip
    rm dynCluster-master.zip
    ```
    ![](https://github.com/kosukeimai/dynCluster/blob/master/images/unzip.png)


16. Final step: build the dynCluster package!
    ```sh
    cd ~/dynCluster-master/
    R CMD build .
    R CMD check .
    R CMD check --as-cran .
    R CMD INSTALL .
    ```
    ![](https://github.com/kosukeimai/dynCluster/blob/master/images/build-dynCluster.png)