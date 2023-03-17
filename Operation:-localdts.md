**Synopsis:** Get date time string - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py localdts [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to "serebo_blackbox\\blackbox.sdb".

**For example:** 
```
python serebo.py localdts --bbpath="serebo_blackbox\\blackbox.sdb"
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py localdts

SEREBO Black Box: <serebo_blackbox.sereboDB.SereboDB object at 0x0000021AFC8BFC50>
Black Box Path:   D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Date Time Stamp:  2018:6:20:17:18:30:266548

D:\Dropbox\MyProjects\serebo>
```