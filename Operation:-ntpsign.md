**Synopsis:** Self-sign (self notarization) SEREBO Black Box using NTP (Network Time Protocol) Server.

**Usage:** `python serebo.py ntpsign [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
>python serebo.py ntpsign --bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py ntpsign --bbpath='serebo_blackbox\\blackbox.sdb'

Self-Signing / Self-Notarization ...
SEREBO Black Box:    <serebo_blackbox.sereboDB.SereboDB object at 0x000002C694387160>
Black Box Path:      D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Date Time Stamp:     2018:6:22:7:49:21:373470
Random String:       89RI6V4F&fV*!E#6MP<l!TvYF<7SDo4a
Seconds Since Epoch: 1529653760.2117057
NTP Date Time:       2018:6:22:7:49:20:00000
NTP Server IP:       44.24.199.34

D:\Dropbox\MyProjects\serebo>
```