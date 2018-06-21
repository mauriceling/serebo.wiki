**Synopsis:** Log a file into SEREBO Black Box

**Usage:** `python serebo.py logfile [option]`

where `[option]` can be 

* `fileapth`: Path of file to log in SEREBO black box.
* `description`: (_Optional option_) Explanation string for this entry event. If not given, defaulted to 'NA'.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py logfile \
--filepath=doxygen_serebo  \
--description="Doxygen file for SEREBO"
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py logfile \
--filepath=doxygen_serebo  \
--description="Doxygen file for SEREBO" \
--bbpath='serebo_blackbox\\blackbox.sdb'

File Logging Status ...
SEREBO Black Box: <serebo_blackbox.sereboDB.SereboDB object at 0x000001E9C52AD198>
Black Box Path:   D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Date Time Stamp:  2018:6:21:3:56:7:869453
File Hash:        820b4fabd552168096ac3910aa1600f8:42d8c64f1e41424c076b7e27ab9ade7e4736675c:5a362d525654f81ddd4d3ea289c61bb8bae28f5c95f91885205448ec:bc333b12c7caf53e6d27a92afa01f0df652be9dc2ccaec2665c2c42f:a3e4f6d78e9638b73079141b5637427679ad0bb3913cdb830096db6cbedf930c:8855ee5c0bf473fac117492b9528f87b28a3a7f1a33337eefaeb7a1d0f7b5d4c:05e97c9150b94cf66c4b0a6cd18157bff35607138d313f5f6080d343075c03dd10b489a173443024440bb1becbbb0ad9:14288f2c1db72fe6a34724a58e589d2e9369264fcccf208f7741c13b2731dd04e934c55fe3e89f93287147338311ae6c:39a5cd4f9bf4ce49a96ecb4a4d8de89c7e78193e642a14a71689d42f26b75452a0d5c9a653985b797831506ad4183a2ce660b677aedef65a2ff615b04eb3a9a7:c41626acd9abdcabb6ebcc0cee921e18a0fd1f5d9863afa40eeb4828dc8b66910fe788cc7e99f1741024a8739e4967ccc16c42b374680aadf628c767cb9f809c:5db808cecbeecd2a0acc4db47ad771198c439e4e65738eeb4afe727c94993f021ae21f2236ea93f29fb91355922403c0400a97b66c3648bd72ebc25766c07cce:1322c74f5feef840aaeb57b3e2ce0289f5089b3dd3fc779b9d93c44cfa7c2369
Description:      UserGivenPath :> doxygen_serebo >> AbsolutePath :> D:\Dropbox\MyProjects\serebo\doxygen_serebo >> UserDescription :> Doxygen file for SEREBO
Data Hash:        60f41ceba163bb998ff12dcd4c26aede:4a06ae5b5e8cb476e5b6fa04ca1536ada0fd978f:56395621ddc1d894cad101897601b044b8609714d69940caa3a071b5:7e9c1d14ebc31b3d2f40642fd7cddecfeeec3336fe5434b1bb6f6c91:13c0b12197449bf5de37db4ce5f97d48eebf7e651920e5e921d54784df1054de:9f4d3a70e5042d1b29742c8c4b3309fed7e7b978a19ab05919344e4d1b37e314:34e279e5052838fddcc5429f91c7d8c17b15902d6eaa3e1fb9c02b3e364a89ca636cda690e2c6861e5bc29be2111536e:492d3621a6fa2bc4e7d0e6f431e7b3be2b84d599376b1b355b094306260f6fbfa1bae4472fcc67452ec3d56a27ef4f7d:89d1760e4ac515acb54a0cd5e261d7173c518feaba15620b444e0e40af593cd884cb9ebc09201d456b07d0fc1d55e7a81ccc341d43e65c16fda2d8a78259f575:9524b273544d2793aac2aad05da562bf41e32f38a500a550fc948d0124e7e1aafda0112b2037b62caaa69c2c50ffee16db6ea7358e16e1c8c1898b3a10fefcec:82a0aef0a1fe7d9b4606f4583973bc40f0fe1e23a385c4587e33410dabeb7bb5fcd9febeefee934b2bfa06d761744ae6b45ecf636de119a57e12d2397a513e3c:ffbaa518c607f1d04a8c0d913d292d8c4afc963036c7f4f8417d80ed99d540de

D:\Dropbox\MyProjects\serebo>
```