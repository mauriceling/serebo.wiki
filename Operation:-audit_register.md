**Synopsis:** Check for registration between SEREBO Black Box and SEREBO Notary

**Usage:** `python serebo.py audit_register [option]`

where `[option]` can be 

* `alias`: Alias for SEREBO Notary.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py audit_register \
--alias="NotaryPythonAnywhere" \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py audit_register --alias="NotaryPythonAnywhere" --bbpath='serebo_blackbox\\blackbox.sdb'

Checking SEREBO Black Box registration in SEREBO Notary...
SEREBO Black Box:     <serebo_blackbox.sereboDB.SereboDB object at 0x000002224243EBA8>
Black Box Path:       C:\Users\Maurice Ling\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Notary Alias:         NotaryPythonAnywhere
Notary URL:           https://mauricelab.pythonanywhere.com/serebo_notary/services/call/xmlrpc
Notary Authorization: L+JOtP[JhaU=&=nICvbawR79Z670J&6X)K2M?6Tj(~)>pkO6T?bnXSG>ewn%C1BL~(Zand(OX(kbF98?KChg^9mz2t?Jdyc[nQ0zFlMl03*klxr0qQTE3b6oP1]XJ5^N@#<c#&w#Oa3y@%iw4oulvN6+Qlx@is8Yu0Nmus^XPa6B*0F?gbfqpG#Q+QVA(h99nSN90<S>PCJ6podOiw*8M]GK~]*bsk!uB8wn~$X)6sBR>1MkGLXdaC8idGH^sTnG
Status:               Registration found in SEREBO Notary

D:\Dropbox\MyProjects\serebo>
```