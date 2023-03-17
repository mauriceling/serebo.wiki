**Synopsis:** Search SEREBO Black Box data log for a description - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py searchdesc [option]`

where `[option]` can be 

* `message`: Case sensitive search term.
* `mode`: (_Optional option_) Mode of search. Allowable modes are 'like' and 'exact'. If mode is 'like', wildcards such as '_' (matches any single character) and '%' (matches any number of characters). If not given, defaulted to 'like'.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py searchdesc --mode="like" --message="%Not%" --bbpath="serebo_blackbox\\blackbox.sdb"
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py searchdesc --mode="like" --message="%Not%" --bbpath="serebo_blackbox\\blackbox.sdb"

Search Result (Search by Description) ...

Date Time Stamp: 2018:6:20:16:47:54:553041
Message: 82ad9c85f8bf3307f532a10317d822a0:9227dfee55392056961ab89d058cf2766686504f:87916280b3defac05759ea2c6292b18dd5d84c0b3796cab00b776a87:97d058bb83bc8119c97ba39c561bb719c6a5788d45deaccca2ae26ef12269049:768320fae50b866bef275c770df2f1d47b0bf18cf345aca69454ee1ee05efb59928b65175b12c98d7a7c7747aa7ebdfb:be0752646b2c0c5603b5bd823fd0e6acfe471cc43f16fe20ce5a6c2c59705d63d0ceb7569a76e1757bd337ea44b8a7ade26a3ec6a880f3e1bd75c5957311696a
Description: Notarization with SEREBO Notary | Black Box Code: =HY<5V~y7T)u+#v!D2OPo=%oWE%yLWWF | Black Box Date Time: 2018:6:20:16:47:53:135727 | Notary Code: v)I<((&zzj)#q02]<d7rrU&9E&iNK>ks | Notary Date Time: 2018:6:20:16:48:56:782083 | Notary URL: https://mauricelab.pythonanywhere.com/serebo_notary/services/call/xmlrpc

Date Time Stamp: 2018:6:20:16:59:21:995185
Message: e8c66f932b77338346cfef5422ff2c66:41f26f5c21e85f666755a9ec3db993fdd2e00ee2:3c355d1f8a777b73e3be645b854f24685b435c46c0633baca1e3ef68:296c6653686fe9e3f8a234bd3a7635e93ef182c792849a3489a8adec65c6a794:f0bfd9768f317286b6609f7fb5cea25d52c5789be2e73953087b188d8cba705a6c886cb8dc10437d62787d5655b09827:b0c4b19a6e9062979aff7ae318a70ab97dc0f10cf96260df8ce985aeedc1ef5db5025022ea6ccf20d5dc7a8b8c510de5abaa765c2569d40fe41fed153553d93d
Description: Notarization with SEREBO Notary | Black Box Code: 3I+P>v(#]k3yjG=84ZvM*FHQbgCDRhT9 | Black Box Date Time: 2018:6:20:16:59:20:589392 | Notary Code: m>CCD&i0Q8@c^Ol8Ybp7wd3vN^Y&8X]> | Notary Date Time: 2018:6:20:17:0:24:229591 | Notary URL: https://mauricelab.pythonanywhere.com/serebo_notary/services/call/xmlrpc

Date Time Stamp: 2018:6:21:6:25:5:845925
Message: Change notary alias from NotaryPythonAnywhere to testAlias
Description: NA

Date Time Stamp: 2018:6:21:6:37:38:667453
Message: Change notary alias from testAlias to NotaryPythonAnywhere
Description: NA


D:\Dropbox\MyProjects\serebo>
```