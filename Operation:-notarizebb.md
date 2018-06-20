**Synopsis:** Notarize SEREBO Black Box with SEREBO Notary

**Usage:** `python serebo.py notarizebb [option]`

where `[option]` can be 

* `alias`: Alias for SEREBO Notary.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py notarizebb \
--alias="NotaryPythonAnywhere" \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py notarizebb --alias="NotaryPythonAnywhere" --bbpath='serebo_blackbox\\blackbox.sdb'

Notarizing SEREBO Black Box with SEREBO Notary...
SEREBO Black Box:       <serebo_blackbox.sereboDB.SereboDB object at 0x0000017179A2FC50>
Black Box Path:         D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Notary Alias:           NotaryPythonAnywhere
Notary URL:             https://mauricelab.pythonanywhere.com/serebo_notary/services/call/xmlrpc
Notary Authorization:   L+JOtP[JhaU=&=nICvbawR79Z670J&6X)K2M?6Tj(~)>pkO6T?bnXSG>ewn%C1BL~(Zand(OX(kbF98?KChg^9mz2t?Jdyc[nQ0zFlMl03*klxr0qQTE3b6oP1]XJ5^N@#<c#&w#Oa3y@%iw4oulvN6+Qlx@is8Yu0Nmus^XPa6B*0F?gbfqpG#Q+QVA(h99nSN90<S>PCJ6podOiw*8M]GK~]*bsk!uB8wn~$X)6sBR>1MkGLXdaC8idGH^sTnG
Notary Date Time Stamp: 2018:6:20:17:0:24:229591
Date Time Stamp:        2018:6:20:16:59:20:589392
Black Box Code:         3I+P>v(#]k3yjG=84ZvM*FHQbgCDRhT9
Notary Code:            m>CCD&i0Q8@c^Ol8Ybp7wd3vN^Y&8X]>
Cross-Signing Code:     e8c66f932b77338346cfef5422ff2c66:41f26f5c21e85f666755a9ec3db993fdd2e00ee2:3c355d1f8a777b73e3be645b854f24685b435c46c0633baca1e3ef68:296c6653686fe9e3f8a234bd3a7635e93ef182c792849a3489a8adec65c6a794:f0bfd9768f317286b6609f7fb5cea25d52c5789be2e73953087b188d8cba705a6c886cb8dc10437d62787d5655b09827:b0c4b19a6e9062979aff7ae318a70ab97dc0f10cf96260df8ce985aeedc1ef5db5025022ea6ccf20d5dc7a8b8c510de5abaa765c2569d40fe41fed153553d93d

D:\Dropbox\MyProjects\serebo>
```