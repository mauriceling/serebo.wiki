**Synopsis:** Self-sign (self notarization) SEREBO Black Box

**Usage:** `python serebo.py selfsign [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py selfsign --bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py selfsign \
--bbpath='serebo_blackbox\\blackbox.sdb'

Self-Signing / Self-Notarization ...
SEREBO Black Box: <serebo_blackbox.sereboDB.SereboDB object at 0x000001FA7724FC50>
Black Box Path:   D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Date Time Stamp:  2018:6:20:16:27:52:666944
Random String:    nO0b6BVG2S]tRXrp(Q2AODa&o854Gbzi

D:\Dropbox\MyProjects\serebo>```