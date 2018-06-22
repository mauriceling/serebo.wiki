**Synopsis:**  Check for accuracy in data log and blockchain mapping in SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py audit_data_blockchain [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py audit_data_blockchain \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py audit_data_blockchain --bbpath='serebo_blackbox\\blackbox.sdb'

Audit SEREBO Black Box - Accuracy in Data Log to Blockchain Mapping...

Verified record 1 mapping
Verified record 2 mapping
Verified record 3 mapping
Verified record 10 mapping
Verified record 4 mapping
Verified record 5 mapping
Verified record 7 mapping
Verified record 6 mapping
Verified record 8 mapping
Verified record 9 mapping

D:\Dropbox\MyProjects\serebo>
```