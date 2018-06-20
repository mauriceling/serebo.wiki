**Synopsis:** Register SEREBO Black Box with SEREBO Notary

**Usage:** `python serebo.py register [option]`

where `[option]` can be 

* owner: Owner's or administrator's name.
* email: Owner's or administrator's email.
* alias: Alias for this SEREBO Notary.
* notaryURL: (_Optional option_) URL for SEREBO Notary web service. If not given, defaulted to "https://mauricelab.pythonanywhere.com/serebo_notary/services/call/xmlrpc"
* bbpath: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** `python serebo.py register --alias="NotaryPythonAnywhere" --notaryURL="https://mauricelab.pythonanywhere.com/serebo_notary/services/call/xmlrpc" --owner="Maurice HT Ling" --email="mauriceling@acm.org" --bbpath='serebo_blackbox\\blackbox.sdb'python serebo.py init --bbpath='serebo_blackbox\\blackbox.sdb'`

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py register \
--alias="NotaryPythonAnywhere" \
--notaryURL="https://mauricelab.pythonanywhere.com/serebo_notary/services/call/xmlrpc" \
--owner="Maurice HT Ling" \
--email="mauriceling@acm.org" \
--bbpath='serebo_blackbox\\blackbox.sdb'

Registering SEREBO Black Box with SEREBO Notary...
SEREBO Black Box:       <serebo_blackbox.sereboDB.SereboDB object at 0x0000021BAC6FEC88>
Black Box Path:         D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Black Box ID:           c$KQrdh2MvnfeFDmc4SWqCv%AzlZp^=Vw>)3LTpIx^vp?EMzBGMs7j)V~I!6=aTn0qTZY0kL!4LwEWobrR>%5qYNxr<)^0BCxu]Yb)>gR0xInUNImw]r@R3g&=8^3ZGH>IdgG!+<N9Ya0(ag=r*MF>esvKM=8jEi)zI?MsM<MD1oKo^>i1xE~)l2t3O9n&c65~bZ(k?q6U!@idRk2l^IXCA)@UFBA@?G1T7H65L!f~Id!7EZdirb7@VQ5Z921>@*SL^X[o5aP(#4)dgh@]tu6(ou9S!kl]hG6x4FUj95M?<0gYkIoB@[5y5$MUi~kYd2Ax5DOb0M#xDT)DcNpBxwe%AWe>pqbric0]Ty8R$iye#7O]YVw$pYAO3]~>si%!(kFJY2O70DNEkKHfLFEaLI)^N)(ZdR+V0q*fDYBs4ktlux*>DRCzvQ~os4HkvwNrP1ZRD(@tr6sVX)zISj[A5&*V2HuZt$ECc@IW5yEAWk=auLQmh*bFMPSDr2w2YSJXU&
Notary URL:             https://mauricelab.pythonanywhere.com/serebo_notary/services/call/xmlrpc
Notary Authorization:   KXAjlO+z@b9Lu0=1cB%j&U2mY@g50igAqllf%!769qY?iIS^pF([gpeYJLGb+DZNrf>uXIC@^tijW@ijBbxJ4kyf5~i[]V(XQgKaekB39FnXbxgu~O=kP[Vn@gxpBwS<#xS!Q^cM!]weZujf?iol[Ov[y$&mtGuCg3H!Y>9IJi~)2k9QtFPtKrNUw*8grq?430c8S>ZZlMLTNSwYQp!8D>IP]5^+cJi4@7knDh~<TGHCM(^32e624*7*ZcknrRNj
Notary Date Time Stamp: 2018:6:20:16:16:31:216823

D:\Dropbox\MyProjects\serebo>```