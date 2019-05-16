This document describes how to reproduce the sequence number issue in MSocket. 

**Error**: The MSocket library gets stuck after it runs out of positive sequence number space. 

**Symptom**: The client is unable to read some trailing bytes that the server sent and is stuck in the read method.

**How to reproduce**:

```
bash
```