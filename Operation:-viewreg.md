**Synopsis:** View current SEREBO Notary registrations for current SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py viewreg [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py viewreg --bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py viewreg --bbpath='serebo_blackbox\\blackbox.sdb'
SEREBO Black Box:     <serebo_blackbox.sereboDB.SereboDB object at 0x000002B3EE4AD240>
Black Box Path:       D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Notary Registrations: 
{"3": {"Date Time Stamp": "2018:6:20:16:37:17:386285", 
       "Notary Alias": "NotaryPythonAnywhere", 
       "Owner": "Maurice HT Ling", 
       "Email": "mauriceling@acm.org", 
       "Notary Date Time Stamp": "2018:6:20:16:38:19:609507", 
       "Notary Authorization": "L+JOtP[JhaU=&=nICvbawR79Z670J&6X)K2M?6Tj(~)>pkO6T?bnXSG>ewn%C1BL~(Zand(OX(kbF98?KChg^9mz2t?Jdyc[nQ0zFlMl03*klxr0qQTE3b6oP1]XJ5^N@#<c#&w#Oa3y@%iw4oulvN6+Qlx@is8Yu0Nmus^XPa6B*0F?gbfqpG#Q+QVA(h99nSN90<S>PCJ6podOiw*8M]GK~]*bsk!uB8wn~$X)6sBR>1MkGLXdaC8idGH^sTnG", 
       "Notary URL": "https://mauricelab.pythonanywhere.com/serebo_notary/services/call/xmlrpc"}}

D:\Dropbox\MyProjects\serebo>
```