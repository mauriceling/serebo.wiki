**Synopsis:** Initialize SEREBO Black Box

**Usage:** `python serebo.py init [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, it is defaulted to 'serebo_blackbox\\blackbox.sdb'

**For example:** 
```
python serebo.py init --bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py init

SEREBO Black Box: <serebo_blackbox.sereboDB.SereboDB object at 0x00000220DF92FC18>
Black Box Path:   D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb

D:\Dropbox\MyProjects\serebo>```