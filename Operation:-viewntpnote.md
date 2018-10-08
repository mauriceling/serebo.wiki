**Synopsis:** View all self-notarization(s) by NTP time server for this SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py viewntpnote [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py viewntpnote \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>>python serebo.py viewntpnote \
--bbpath='serebo_blackbox\\blackbox.sdb'

Black Box Path: serebo_blackbox\blackbox.sdb

Self-Notarization(s) by NTP Time Server(s) ...

Date Time Stamp: 2018:6:22:7:49:21:373470
Random Code: 89RI6V4F&fV*!E#6MP<l!TvYF<7SDo4a
NTP Seconds Since Epoch: Seconds Since Epoch: 1529653760.2117057
NTP Date Time: NTP Date Time: 2018:6:22:7:49:20:00000
NTP Server IP: NTP Server IP: 44.24.199.34

Date Time Stamp: 2018:6:22:7:53:11:791464
Random Code: Hr997LL>yRF@wCddPyetuSuEe+3h<U!G
NTP Seconds Since Epoch: Seconds Since Epoch: 1529653990.6301885
NTP Date Time: NTP Date Time: 2018:6:22:7:53:10:00000
NTP Server IP: NTP Server IP: 118.189.177.157

Date Time Stamp: 2018:10:8:2:38:6:960648
Random Code: ?KNwB26p$)c!tR@mz&qHF>9pGApN$wHK
NTP Seconds Since Epoch: Seconds Since Epoch: 1538966287.2442155
NTP Date Time: NTP Date Time: 2018:10:8:2:38:7:00000
NTP Server IP: NTP Server IP: 141.32.131.246

D:\Dropbox\MyProjects\serebo>
```