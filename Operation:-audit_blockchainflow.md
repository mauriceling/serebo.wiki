**Synopsis:** Trace the decendancy of blockchain records (also known as blocks) within SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py audit_blockchainflow [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py audit_blockchainflow \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py audit_blockchainflow --bbpath='serebo_blackbox\\blackbox.sdb'

Trace SEREBO Black Box Blockchain's block decendancy ...

Verified - Record 1 was used as parent record in record 2
Verified - Record 2 was used as parent record in record 3
Verified - Record 3 was used as parent record in record 4
Verified - Record 4 was used as parent record in record 5
Verified - Record 5 was used as parent record in record 6
Verified - Record 6 was used as parent record in record 7
Verified - Record 7 was used as parent record in record 8
Verified - Record 8 was used as parent record in record 9
Verified - Record 9 was used as parent record in record 10

D:\Dropbox\MyProjects\serebo>
```