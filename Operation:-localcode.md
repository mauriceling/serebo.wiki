**Synopsis:** Generate a random string, and log this generation into SEREBO Black Box.

**Usage:** `python serebo.py localcode [option]`

where `[option]` can be 

* `length`: Length of random string to generate.
* `description`: (_Optional option_) Explanation string for this entry event. If not given, defaulted to None.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py localcode \
--length=10 --description="Notarizing certificate ABC123" \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py localcode \
--length=10 --description="Notarizing certificate ABC123" \
--bbpath='serebo_blackbox\\blackbox.sdb'

Generate Random String (Local) ...
SEREBO Black Box: <serebo_blackbox.sereboDB.SereboDB object at 0x0000027D84E2D0B8>
Black Box Path:   D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Date Time Stamp:  2018:6:21:4:37:33:166553
Random String:    O^[U9A@vOv

D:\Dropbox\MyProjects\serebo>
```