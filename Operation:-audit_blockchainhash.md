**Synopsis:** Check for accuracy in blockchain hash generation within SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py audit_blockchainhash [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py audit_blockchainhash \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py audit_blockchainhash --bbpath='serebo_blackbox\\blackbox.sdb'

Audit SEREBO Black Box Blockchain Records ...

Verified record 1 in Blockchain
Verified record 2 in Blockchain
Verified record 3 in Blockchain
Verified record 4 in Blockchain
Verified record 5 in Blockchain
Verified record 6 in Blockchain
Verified record 7 in Blockchain
Verified record 8 in Blockchain
Verified record 9 in Blockchain
Verified record 10 in Blockchain

D:\Dropbox\MyProjects\serebo>
```