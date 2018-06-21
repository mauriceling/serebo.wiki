**Synopsis:** Search SEREBO Black Box data log for a message - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py searchmsg [option]`

where `[option]` can be 

* `term`: Case sensitive search term.
* `mode`: (_Optional option_) Mode of search. Allowable modes are 'like' and 'exact'. If mode is 'like', wildcards such as '_' (matches any single character) and '%' (matches any number of characters). If not given, defaulted to 'like'.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py searchmsg \
--mode='like' --term="Change notary alias%" \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py searchmsg \
--mode='like' --term="Change notary alias%" \
--bbpath='serebo_blackbox\\blackbox.sdb'

Search Result (Search by Message) ...

Date Time Stamp: 2018:6:21:6:25:5:845925
Message: Change notary alias from NotaryPythonAnywhere to testAlias
Description: NA

Date Time Stamp: 2018:6:21:6:37:38:667453
Message: Change notary alias from testAlias to NotaryPythonAnywhere
Description: NA


D:\Dropbox\MyProjects\serebo>
```