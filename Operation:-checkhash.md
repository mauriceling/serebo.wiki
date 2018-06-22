**Synopsis:** Compare record hash from SEREBO Black Box with that in 
    a hash file - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py checkhash [option]`

where `[option]` can be 

* `hashfile`: File path to hash file.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py checkhash \
--hashfile=sereboBB_hash \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py checkhash --hashfile=sereboBB_hash --bbpath='serebo_blackbox\\blackbox.sdb'

Compare record hash from SEREBO Black Box with that in a hash file...

Verified record 1 hash between Data Log and Hash file
Verified record 2 hash between Data Log and Hash file
Verified record 3 hash between Data Log and Hash file
Verified record 10 hash between Data Log and Hash file
Verified record 4 hash between Data Log and Hash file
Verified record 5 hash between Data Log and Hash file
Verified record 7 hash between Data Log and Hash file
Verified record 6 hash between Data Log and Hash file
Verified record 8 hash between Data Log and Hash file
Verified record 9 hash between Data Log and Hash file

D:\Dropbox\MyProjects\serebo>
```