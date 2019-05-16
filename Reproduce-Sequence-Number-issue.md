This document describes how to reproduce the sequence number issue in MSocket. 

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
````
ant jar 
```
change directory to exampleScripts:
```
cd exampleScripts
````