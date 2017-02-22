
#**目的**

1.實作SparkR on YARN mode

2.實作SparkR on Spark Standalone mode

#**版本**

Hadoop-2.7.3

Spark-2.1.0

Scala-2.11.8

R-3.3.2      

RStudio-1.0.44


#**安裝** 
###(安裝路徑：/usr/local/)

 1.Hadoop基本安裝（see hadoopcluster)

 2.安裝Spark,Scala,R到所有機器

 3.選定至少一台電腦安裝RStudio


#**SparkR on YARN**

##讓Spark跑在YARN上：

####Set Spark environment variables
 
vim ~/.bashrc

```{bash}
# Set HADOOP_HOME
export HADOOP_HOME=/usr/local/hadoop
    
# Set SPARK_HOME
export SPARK_HOME=/usr/local/spark
``` 
source ~/.bashrc

	
####Configure spark-env.sh

   cd /usr/local/spark/conf
   cp spark-env.sh.template spark-env.sh
   
   vim spark-env.sh
```{bash}
   export HADOOP_CONF_DIR=/usr/local/hadoop/etc/hadoop
```

####使用RStudio執行指令

```{r}
#connent to hdfs
Sys.setenv(HADOOP_HOME="/usr/local/hadoop")
Sys.setenv(HADOOP_CMD="/usr/local/hadoop/bin/hadoop")
Sys.setenv(HADOOP_STREAMING="/usr/local/hadoop/share/hadoop/tools/lib/hadoop-streaming-2.7.3.jar")
library(rmr2)
library(rhdfs)
hdfs.init()
#create SparkR session
Sys.setenv(SPARK_HOME = "/usr/local/spark")
library(SparkR, lib.loc = c(file.path(Sys.getenv("SPARK_HOME"), "R", "lib")))
sparkR.session(master = "yarn-client", sparkConfig = list(spark.driver.memory = "4g", spark.executor.memory = "6g",spark.executor.instances = "6"))
```  

參考 

http://spark.apache.org/docs/latest/running-on-yarn.html

http://spark.apache.org/docs/latest/sparkr.html#upgrading-to-sparkr-210

#**SparkR on Spark Standalone**

####Configure slaves

   cd /usr/local/spark/conf
   cp slaves.template slaves

   vim spark-env.sh

  **for example:**
```{bash}
slave1
slave2
```
####Configure spark-defaults.conf
 
   cd /usr/local/spark/conf
   cp spark-defaults.conf.template spark-defaults.conf

vim spark-defaults.conf
```{bash}
spark.yarn.jars hdfs://hadoop-ha/user/spark/share/jars/*
```
#####Start Spark standalone
   cd /usr/local/spark/sbin
   ./start-all.sh

####使用RStudio執行指令
```{r}
sparkR.session(master = "spark://master-ip:7077", sparkConfig = list(spark.driver.memory = "4g", spark.executor.memory = "6g"))
```


#**記憶體配置**
參考 https://www.cloudera.com/documentation/enterprise/5-2-x/topics/cdh_ig_yarn_tuning.html

用Cloudera提供的試算表配置記憶體

設定yarn-site.xml mapred-site.xml

#**SparkR指令**
http://spark.apache.org/docs/latest/api/R/index.html

#**其他**
##不使用RStudio啟動
cd /usr/local/spark/bin
###SparkR on YARN
./sparkR --master yarn-client --executor-memory 4G
###SparkR on Spark Cluster
./sparkR --master spark://master-ip:7077 --executor-memory 4G

Stop SparkR session
```{r}
sparkR.session.stop()
```