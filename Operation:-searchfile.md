**Synopsis:** Search SEREBO Black Box data log for a file log - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py searchfile [option]`

where `[option]` can be 

* `fileapth`: Path of file to search in SEREBO black box.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py searchfile --filepath=doxygen_serebo \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py searchfile --filepath=doxygen_serebo --bbpath='serebo_blackbox\\blackbox.sdb'

Search Result (Search by File) ...

File Path: doxygen_serebo
Absolute File Path: D:\Dropbox\MyProjects\serebo\doxygen_serebo

Date Time Stamp: 2018:6:21:3:56:7:869453
Message: 820b4fabd552168096ac3910aa1600f8:42d8c64f1e41424c076b7e27ab9ade7e4736675c:5a362d525654f81ddd4d3ea289c61bb8bae28f5c95f91885205448ec:bc333b12c7caf53e6d27a92afa01f0df652be9dc2ccaec2665c2c42f:a3e4f6d78e9638b73079141b5637427679ad0bb3913cdb830096db6cbedf930c:8855ee5c0bf473fac117492b9528f87b28a3a7f1a33337eefaeb7a1d0f7b5d4c:05e97c9150b94cf66c4b0a6cd18157bff35607138d313f5f6080d343075c03dd10b489a173443024440bb1becbbb0ad9:14288f2c1db72fe6a34724a58e589d2e9369264fcccf208f7741c13b2731dd04e934c55fe3e89f93287147338311ae6c:39a5cd4f9bf4ce49a96ecb4a4d8de89c7e78193e642a14a71689d42f26b75452a0d5c9a653985b797831506ad4183a2ce660b677aedef65a2ff615b04eb3a9a7:c41626acd9abdcabb6ebcc0cee921e18a0fd1f5d9863afa40eeb4828dc8b66910fe788cc7e99f1741024a8739e4967ccc16c42b374680aadf628c767cb9f809c:5db808cecbeecd2a0acc4db47ad771198c439e4e65738eeb4afe727c94993f021ae21f2236ea93f29fb91355922403c0400a97b66c3648bd72ebc25766c07cce:1322c74f5feef840aaeb57b3e2ce0289f5089b3dd3fc779b9d93c44cfa7c2369
Description: UserGivenPath :> doxygen_serebo >> AbsolutePath :> D:\Dropbox\MyProjects\serebo\doxygen_serebo >> UserDescription :> Doxygen file for SEREBO


D:\Dropbox\MyProjects\serebo>
```