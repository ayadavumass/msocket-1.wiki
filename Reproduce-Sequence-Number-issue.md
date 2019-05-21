This document describes how to reproduce the sequence number issue in MSocket. 

**Pre-requisite**: `JRE 1.7+`,`JDK 1.7+`, `ant`

**Error**: The MSocket library gets stuck after it runs out of positive sequence number space. 

**Symptom**: The client is unable to read some trailing bytes that the server sent and is stuck in the read method.

**How to reproduce**:
Get the code from the git repo:
```
git clone https://github.com/ayadavumass/msocket-1.git
```
change to the **errorcorrection** branch:
```
git checkout errorcorrection
```

build the jar file:
```
ant jar 
```

change directory to exampleScripts:
```
cd exampleScripts
```
compile the server and client code as:
```
javac -cp ../jars/msocket-1.0.0.jar:. MSocket*.java
```
run the server code as:
```
java -cp ../jars/msocket-1.0.0.jar:. MSocketServer
```
run the client code as:
```
java -cp ../jars/msocket-1.0.0.jar:. MSocketClient localhost 2147483645 1000001
```
Here second and third arguments are the number of bytes the client wants to request from the server in the first and second round respectively. Now if you set the second argument to **Integer.MAX_VALUE-2** and the third argument to **1000001**, the msocket code will get stuck. 

The logger configuration file is in **exampleScripts** folder under the name **logging.properties**. Log levels can be changed from there. 