**Synopsis:** Check for equal numbers of records in data log and blockchain in SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py audit_count [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py audit_count --bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py audit_count --bbpath='serebo_blackbox\\blackbox.sdb'

Audit SEREBO Black Box Data Count ...

Date time stamp match - Record 1
Date time stamp match - Record 2
Date time stamp match - Record 3
Date time stamp match - Record 10
Date time stamp match - Record 4
Date time stamp match - Record 5
Date time stamp match - Record 7
Date time stamp match - Record 6
Date time stamp match - Record 8
Date time stamp match - Record 9
Number of records in datalog matches the number of records in blockchain

```