**Synopsis:** Dump out record hash from SEREBO Black Box into a file - This operation does not insert any records into SEREBO Black Box.

The dump file will be in the format of `record ID | date time stamp | hash`, one record per row.

**Usage:** `python serebo.py dumphash [option]`

where `[option]` can be 

* `outputf`: (_Optional option_) Output file path. If not given, defaulted to 'sereboBB_hash'
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py dumphash \
--outputf=sereboBB_hash \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py dumphash \
--outputf=sereboBB_hash \
--bbpath='serebo_blackbox\\blackbox.sdb'

Dump SEREBO Black Box Data Log Hashes ...

SEREBO Black Box:  <serebo_blackbox.sereboDB.SereboDB object at 0x000001EE96D30710>
Black Box Path:    D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Output File Path:  D:\Dropbox\MyProjects\serebo\sereboBB_hash
Number of Records: 10

D:\Dropbox\MyProjects\serebo>
```