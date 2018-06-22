**Synopsis:** Backup SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py backup [option]`

where `[option]` can be 

* `backuppath`: (_Optional option_) Path for backed-up SEREBO black box. If not given, defaulted to 'blackbox_backup.sdb'.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py backup \
--backuppath='blackbox_backup.sdb' \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py backup --backuppath='blackbox_backup.sdb' --bbpath='serebo_blackbox\\blackbox.sdb'

Backup SEREBO Black Box ...

Black Box Path: D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Backup Path:    D:\Dropbox\MyProjects\serebo\blackbox_backup.sdb

D:\Dropbox\MyProjects\serebo>
```