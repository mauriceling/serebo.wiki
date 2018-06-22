**Synopsis:** Dump out data (text backup) from SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py dump [option]`

where `[option]` can be 

* `dumpfolder`: (_Optional option_) Folder to save dump files.If not given, defaulted to '.' (current working directory).
* `fileprefix`: (_Optional option_) Prefix for individual dump files. If not given, defaulted to 'dumpBB'.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py dump \
--dumpfolder='.' \
--fileprefix='dumpBB' \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py dump \
--dumpfolder='.' --fileprefix='dumpBB' \
--bbpath='serebo_blackbox\\blackbox.sdb'

Dump out data (text backup) from SEREBO Black Box ...

select key,value from metadata
metadata table dumped into D:\Dropbox\MyProjects\serebo\dumpBB_metadata.csv
Number of records dumped: 4

select dtstamp,alias,owner,email,notaryDTS,notaryAuthorization,notaryURL from notary
notary table dumped into D:\Dropbox\MyProjects\serebo\dumpBB_notary.csv
Number of records dumped: 1

select dtstamp,key,value from systemdata
systemdata table dumped into D:\Dropbox\MyProjects\serebo\dumpBB_systemdata.csv
Number of records dumped: 26

select dtstamp,hash,data,description from datalog
datalog table dumped into D:\Dropbox\MyProjects\serebo\dumpBB_datalog.csv
Number of records dumped: 12

select c_ID,c_dtstamp,c_randomstring,c_hash,p_ID,p_dtstamp,p_randomstring,p_hash,data from blockchain
blockchain table dumped into D:\Dropbox\MyProjects\serebo\dumpBB_blockchain.csv
Number of records dumped: 12

select dtstamp,fID,description from eventlog
eventlog table dumped into D:\Dropbox\MyProjects\serebo\dumpBB_eventlog.csv
Number of records dumped: 12

select dtstamp,fID,key,value from eventlog_datamap
eventlog_datamap table dumped into D:\Dropbox\MyProjects\serebo\dumpBB_eventlog_datamap.csv
Number of records dumped: 36


D:\Dropbox\MyProjects\serebo>
```