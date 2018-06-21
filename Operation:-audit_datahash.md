**Synopsis:** Check for accuracy of hash generations in data log within SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py audit_datahash [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py audit_datahash --bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py audit_datahash --bbpath='serebo_blackbox\\blackbox.sdb'

Audit SEREBO Black Box Data Log Records ...

Verified record 1 in data log
Verified record 2 in data log
Verified record 3 in data log
Verified record 4 in data log
Verified record 5 in data log
Verified record 6 in data log
Verified record 7 in data log
Verified record 8 in data log
Verified record 9 in data log
Verified record 10 in data log

D:\Dropbox\MyProjects\serebo>
```