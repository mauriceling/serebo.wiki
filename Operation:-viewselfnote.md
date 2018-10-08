**Synopsis:** View self-notarization(s) for current SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py viewselfnote [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py viewselfnote \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>>python serebo.py viewselfnote \
--bbpath='serebo_blackbox\\blackbox.sdb'

Black Box Path: serebo_blackbox\blackbox.sdb

Self Notarization(s) ...

Date Time Stamp: 2018:6:20:16:27:52:666944
Hash: nO0b6BVG2S]tRXrp(Q2AODa&o854Gbzi

D:\Dropbox\MyProjects\serebo>
```