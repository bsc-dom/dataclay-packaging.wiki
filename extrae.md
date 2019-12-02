# Getting started 
This instructions will allow you to obtain Paraver traces using Extrae API in dataClay and COMPSs. 

### Supported/Tested versions 

* Extrae 3.6.1 
* COMPSs 2.4

Index: 
1. Prerequisites
2. Preparing intervention (only needed first time)
3. Preparing dataClay Event values (only needed first time)
4. Prepare Extrae environment
5. Tracing
6. Extrae Merge (no COMPSs)
7. Paraver
8. Examples

## 1. Prerequisites 
Install Extrae 3.6.1 from https://tools.bsc.es/  
**NOTE that if your application also uses COMPSs, COMPSs includes Extrae usually in /opt/COMPss/Dependencies/extrae **

## 2. Preparing intervention (only needed first time)

### 2.1. Java
In order to create Extrae Events we intervene dataClay Java code (LogicModule, Java Execution Environments, Storage Location and Java clients) by using AspectJ functionality. For that, we can find a pre-defined Aspects in:

https://storage.bsc.es/gitlab/object_storage/poas/tree/master/PersistentObjects/aspects/extrae

**If we want to change which code are we tracing in Java, we need to modify this file**

Once modified/checked, the next step is to compile the aspects and create a JAR file containing them. 

`ajc $ASPECTS_DIR/*.aj -cp ${DATACLAY_CLASSPATH}:${DATACLAY_LIB_PATH}/aspectjrt-1.9.2.jar -outxml -outjar $ASPECTS_JAR_FILE`

We will keep our jar ASPECTS_JAR_FILE with compiled aspects for later.

### 2.2. Python 

In Python the intervention is done by using decorators. Once Extrae is activated, we decorate the functions of dataClay classes specified. In order to specify which classes, we need to directly modify source code file: 

https://storage.bsc.es/gitlab/object_storage/poas/blob/master/PersistentObjects/pyclay/src/dataclay/paraver/__init__.py 

And change the global variable `CLASSES_WITH_EXTRAE_DECORATORS`

**NOTE that currently we can ONLY instrument Python classes and not standalone functions or variables.**

## 3. Preparing dataClay Event values (only needed first time)

In Paraver you have three important concepts: 
* TASK ID: it identifies a process (in our case instances of clients, logic module, data services and python execution environments) 
* EVENT TYPE: it identifies the type of an event. In our case all the events have the same type 8000010 that is understood as "dataClay Event" in coordination with COMPSs
* EVENT VALUE: it identifies the event itself. Event value 0 means exiting "previous method". 

Since we have different instances in different nodes we cannot create event values on demand (a store event in Storage Location 1 should have same value than a storage event in Storage Location 2). Therefore, we create a fixed list of event values per fully qualified method name: it means fully qualified class name + method name. 
For example: 

`
dataclay.serialization.java.lang.StringWrapper.deserialize=7195
dataclay.loader.ExecutionObjectLoader.getOrNewPersistentInstance=5589
`

We define to files read by dataClay Extrae interception with Event values, one per each language. 

### 3.1. Java 

A properties file with Extrae event values MUST be located here: 

https://storage.bsc.es/gitlab/object_storage/poas/blob/master/PersistentObjects/src/dataclay/properties/paraver_values.properties 

Note that maybe not all methods are here since once it is generated and new classes or packages appear, new values are required. 

In order to make this task easier just call: 

`java -jar $DATACLAY_JAR dataclay.paraver.ParaverValuesGenerator`

Which generates a properties file that must replace the one specified before. 

Also, check https://storage.bsc.es/gitlab/object_storage/poas/blob/master/PersistentObjects/src/dataclay/paraver/ParaverValuesGenerator.java to see all "ignored" packages. 

**We are using a properties file because it is more lightweight to load than others, but try to not intervene unnecessary methods (like communication generated package)** 
 
### 3.2. Python 

A properties file with Extrae event values for Python MUST be located here: 

https://storage.bsc.es/gitlab/object_storage/poas/blob/master/PersistentObjects/pyclay/src/dataclay/paraver/python_paraver_values.properties

Note that maybe not all methods are here since once it is generated and new classes or packages appear, new values are required. 

In order to make this task easier just call: 

`python pyclay/src/dataclay/paraver/__main__.py`

Which generates a properties file that must replace the one specified before. 

NOTE: currently python storage package is not instrumented.

### 3.3. Python special Extrae shared object 

For python dataClay services we directly call Extrae C functions. We specialized some functions in order to provide missing functionalities in pyextrae. This shared object can be found: 

https://storage.bsc.es/gitlab/object_storage/poas/tree/master/PersistentObjects/pyclay/extrae

And also a script for compiling it: https://storage.bsc.es/gitlab/object_storage/poas/blob/master/PersistentObjects/pyclay/extrae/compile_wrapper.sh  (sorry, for the lack of knowledge here), you may have to modify the script in order to specify EXTRAE_HOME. 

## 4. Prepare Extrae environment

Before starting dataClay services we must specify some environment variables: 

`
export EXTRAE_HOME=<EXTRAE installed dir>
export EXTRAE_CONFIG_FILE=<Config file like poas/PersistentObjects/paraver/extrae/extrae_basic.xml>
export LD_LIBRARY_PATH=$EXTRAE_HOME/lib/:$LD_LIBRARY_PATH
export LD_PRELOAD=$EXTRAE_HOME/lib/libpttrace.so:$LD_PRELOAD
export EXTRAE_SKIP_AUTO_LIBRARY_INITIALIZE=1
`

Note that EXTRAE_CONFIG_FILE points to: https://storage.bsc.es/gitlab/object_storage/poas/blob/master/PersistentObjects/paraver/extrae/extrae_basic.xml 

We could define different Extrae configurations for each Java or Python service. See also https://storage.bsc.es/gitlab/object_storage/poas/blob/master/PersistentObjects/paraver/extrae/extrae_python.xml for Python configuration example. 

** If our environment is shared with COMPSs we can specify EXTRAE_HOME=/opt/COMPSs/Dependencies/extrae **

It is very important to skip Extrae auto library initialize in dataClay. 

## 5. Tracing

Once everything is prepared we can start tracing. 

### 5.1 Start Java services  

We need to provide a Java agent to instrument the aspects defined previously so we start our service like this: 

`java -javaagent:${DATACLAY_LIB_PATH}/aspectjweaver-1.9.2.jar -Daj.weaving.verbose=true -Dorg.aspectj.weaver.showWeaveInfo=true -Dlog4j.configurationFile=$LOG4J_PATH -cp ${ASPECTS_JAR_FILE}:${DATACLAY_CLASSPATH} $SERVICE`

Extrae dependency since it is already defined in the pom.xml (so present in classpath lib)

### 5.2 Start Python services  

In Python we need to specify some environment variables in order to be able to use Extrae: 

`
export DATACLAY_EXTRAE_WRAPPER_LIB=$SCRIPTDIR/pyclay/extrae/dataclay_extrae_wrapper.so
export EXTRAE_CONFIG_FILE=<Config file like poas/PersistentObjects/paraver/extrae/extrae_python.xml>
PYEXTRAE_PATH=$EXTRAE_HOME/libexec:$EXTRAE_HOME/lib
export PYTHONPATH=$PYEXTRAE_PATH:$PYTHONPATH
`

DATACLAY_EXTRAE_WRAPPER_LIB is the shared object library explained in section 3.3 

### 5.3 Run Java clients 

In order to enable Extrae tracing in dataClay, the application must activate it. We must provide the following in the storage.conf or session.properties file: 

`Tracing=True`

For instance: 

`
Account=KmeansUser
Password=KmeansPass
StubsClasspath=./stubs
DataSets=KmeansDS
DataSetForStore=KmeansDS
DataClayClientConfig=./cfgfiles/client.properties
Tracing=True 
`

Next step is to define Extrae environment variables (like services): 

` 
export EXTRAE_HOME=<Extrae home dir>
export EXTRAE_CONFIG_FILE=<Configuration>
export LD_LIBRARY_PATH=$EXTRAE_HOME/lib/:$LD_LIBRARY_PATH
export LD_PRELOAD=$EXTRAE_HOME/lib/libpttrace.so:$LD_PRELOAD
export EXTRAE_SKIP_AUTO_LIBRARY_INITIALIZE=1
`

Finally call the Java application using the Java agent: 

`
java -javaagent:${DATACLAY_LIB_PATH}/aspectjweaver-1.9.2.jar \
-Daj.weaving.verbose=true -Dorg.aspectj.weaver.showWeaveInfo=true \
-Dlog4j.configurationFile=$LOG4J_PATH  -cp $CLASSPATH \
$APP -st $SCRIPTDIR/cfgfiles/session.properties -fc mycol -i 3 -c 10 -f 2 -n 8 -d 1 -dataclay -dctracing
`

Once our application is finished we will have a TRACE.mpits file in our working directory and set-* folders with Extrae temporary files. 

### 5.4 Run COMPSs Java clients 

In order to enable Extrae tracing in dataClay and COMPSs, the application must activate it. We must provide the following in the storage.conf or session.properties file: 

`
Tracing=True
ExtraeStartingTaskID=2
`

Starting task ID must be the first available task ID for dataClay services. It means that if we have 1 COMPSs runtime (task id = 0) and 1 worker (localhost with task id = 1), the first available task ID is 2.  

NOTE: be careful because DataClayClientConfig and StubsClasspath must be absolute dirs in MareNostrum for COMPSs.

We specify our Java agent in COMPSs command and also COMPSs --tracing option: 

`
runcompss --summary --classpath=$CLASSPATH -d --tracing=true \
--graph=false --task_execution=compss --storage_conf=$SCRIPTDIR/cfgfiles/session.properties \
--jvm_workers_opts="-Xms1024m,-Xmx1024m,-Xmn400m,-Dlog4j.configurationFile=$LOG4J_PATH,-javaagent:${DATACLAY_LIB_PATH}/aspectjweaver-1.9.2.jar,-Daj.weaving.verbose=true,-Dorg.aspectj.weaver.showWeaveInfo=true" \
--jvm_master_opts="-Xms1024m,-Xmx1024m,-Xmn400m,-Dlog4j.configurationFile=$LOG4J_PATH,-javaagent:${DATACLAY_LIB_PATH}/aspectjweaver-1.9.2.jar,-Daj.weaving.verbose=true,-Dorg.aspectj.weaver.showWeaveInfo=true" \
consumer.KMeans -fc mycol -i 3 -c 10 -f 2 -n 8 -d 1 -dataclay -dctracing 
`

Once our application is finished we will have our merged .prv file in .COMPSs/task/trace directory. **No merge is needed here**

### 5.5 Run Python clients

Python clients work exactly with same storage.conf or session.properties configurations than Java:

`Tracing=True`

Define same environment variables plus PYTHONPATH including pyextrae ($EXTRAE_HOME/libexec/:$EXTRAE_HOME/lib/) and DATACLAY_EXTRAE_WRAPPER_LIB pointing to our .so file. For instance:

`
export EXTRAE_HOME=/opt/COMPSs/Dependencies/extrae
export EXTRAE_CONFIG_FILE=$POAS_DIR/paraver/extrae/extrae_python.xml
export LD_LIBRARY_PATH=$EXTRAE_HOME/lib/:$LD_LIBRARY_PATH
export LD_PRELOAD=$EXTRAE_HOME/lib/libpttrace.so:$LD_PRELOAD
export EXTRAE_SKIP_AUTO_LIBRARY_INITIALIZE=1
export PYTHONPATH=$(pwd)/stubs:$(pwd)/src:/opt/COMPSs/Bindings/python/2/:$EXTRAE_HOME/libexec/:$EXTRAE_HOME/lib/:$PYTHONPATH
export DATACLAY_EXTRAE_WRAPPER_LIB=$POAS_DIR/pyclay/extrae/dataclay_extrae_wrapper.so
`

Running python with dataClay standalone will generate TRACE.mpits file in our working directory and set-* folders with Extrae temporary files. 

### 5.6 Run COMPSs Python clients

Running python with COMPSs work exactly with same storage.conf or session.properties configurations than Java:

`
Tracing=True
ExtraeStartingTaskID=2 # just for compss
` 

NOTE: be careful because DataClayClientConfig and StubsClasspath in the storage.conf file must be absolute dirs in MareNostrum for COMPSs.

Define same environment variables plus PYTHONPATH including pyextrae ($EXTRAE_HOME/libexec/:$EXTRAE_HOME/lib/) and DATACLAY_EXTRAE_WRAPPER_LIB pointing to our .so file. 

COMPSs uses Java runtime and Java workers among with Python workers, and therefore we must provide our Java instrumentation also. We specify our Java agent for Java COMPSs workers and Pythonpath for python compss workers by command:

`
runcompss --summary -d --classpath=$CLASSPATH --tracing=true \
--pythonpath=$(pwd)/stubs:$(pwd)/src \
--jvm_workers_opts="-Xms1024m,-Xmx1024m,-Xmn400m,-Dlog4j.configurationFile=$LOG4J_PATH,-javaagent:${DATACLAY_LIB_PATH}/aspectjweaver-1.9.2.jar,-Daj.weaving.verbose=true,-Dorg.aspectj.weaver.showWeaveInfo=true" \
--jvm_master_opts="-Xms1024m,-Xmx1024m,-Xmn400m,-Dlog4j.configurationFile=$LOG4J_PATH,-javaagent:${DATACLAY_LIB_PATH}/aspectjweaver-1.9.2.jar,-Daj.weaving.verbose=true,-Dorg.aspectj.weaver.showWeaveInfo=true" \
--lang=python --graph=false --task_execution=compss --storage_conf=$SCRIPTDIR/cfgfiles/session.properties \
src/app/kmeans.py -n 10 -d 2 -c 1 -f 2 --use_storage 
`

Once our application is finished we will have our merged .prv file in .COMPSs/task/trace directory. **No merge is needed here**

## 6. Extrae Merge (no COMPSs)

Once our application finishes we need to merge all the temporary files Extrae created. If you are using COMPSs the COMPSs runtime already merged all the files for you and stored .prv file in .COMPSs/task/traces  

We need to call Extrae merger: 

`
$EXTRAE_HOME/bin/mpi2prv -f TRACE.mpits -no-syn -o "./trace/kmeans_dataclay_trace.prv" 
`

Where ./trace/kmeans_dataclay_trace.prv is the output directory and TRACE.mpits is a file containing pointers to all temporary files (stored by dataClay in current working directory)

## 7. Paraver 

Once the .prv file is created we proceed to load it in Paraver. Two configurations are avaible in dataClay repository: 

* See COMPss and dataClay events: https://storage.bsc.es/gitlab/object_storage/poas/blob/master/PersistentObjects/paraver/cfgs/compss_and_dataclay.cfg
* See only dataClay events: https://storage.bsc.es/gitlab/object_storage/poas/blob/master/PersistentObjects/paraver/cfgs/dataclay.cfg

## 8. Examples 

Following scripts can be used to understand it more (they suppose you have installed COMPss 2.4 in your machine)

* Java Kmeans: https://storage.bsc.es/gitlab/object_storage/poas/blob/master/Performance/K-means/java/run.sh 
* COMPSs Java Kmeans: https://storage.bsc.es/gitlab/object_storage/poas/blob/master/Performance/K-means/java/run_compss.sh
* Python Kmeans: https://storage.bsc.es/gitlab/object_storage/poas/blob/master/Performance/K-means/python/run.sh
* COMPSs Python Kmeans: https://storage.bsc.es/gitlab/object_storage/poas/blob/master/Performance/K-means/python/run_compss.sh 

