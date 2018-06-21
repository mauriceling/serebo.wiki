**Synopsis:** Change alias for a specific SEREBO Notary registration.

**Usage:** `python serebo.py changealias [option]`

where `[option]` can be 

* `alias`: Current alias for the SEREBO Notary to change.
* `newalias`: New alias for the SEREBO Notary.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py changealias \
--alias="NotaryPythonAnywhere" --newalias="testAlias" \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py changealias \
--alias="NotaryPythonAnywhere" \
--newalias="testAlias" \
--bbpath='serebo_blackbox\\blackbox.sdb'

SEREBO Black Box: <serebo_blackbox.sereboDB.SereboDB object at 0x0000015A4D51C2E8>
Black Box Path:   D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Alias:            NotaryPythonAnywhere
New Alias:        testAlias

D:\Dropbox\MyProjects\serebo>
```