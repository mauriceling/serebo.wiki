**Synopsis:** Record data and test hashes of current platform into SEREBO Black Box.

**Usage:** `python serebo.py sysrecord [option]`

where `[option]` can be 

* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py sysrecord --bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py sysrecord --bbpath='serebo_blackbox\\blackbox.sdb'

System Data ...
SEREBO Black Box:      <serebo_blackbox.sereboDB.SereboDB object at 0x00000173B061F0F0>
Black Box Path:        D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
architecture:          64bit:WindowsPE
machine:               AMD64
node:                  LAPTOP-KAJ7BTOJ
platform:              Windows-10-10.0.17134-SP0
processor:             Intel64 Family 6 Model 78 Stepping 3, GenuineIntel
python_build:          v3.6.2:5fd33b5 > Jul  8 2017 04:57:36
python_compiler:       MSC v.1900 64 bit (AMD64)
python_implementation: CPython
python_branch:         v3.6.2
python_revision:       5fd33b5
python_version:        3.6.2
release:               10
system:                Windows
version:               10.0.17134
hashdata:              b'yd6jwAYeqHmzSyxkNOVXTGtDr8dgZIE9LoL9jxRUbqOEuODCysfeJkLJHy3LuQX3Rp4f1Ms5HcfTDAyjdLSpNVJx2vbksBKAAi5VVkhW7MJ9CtlfZBlBvCYbX8Qk8Jw27fsglmaPmbR9BZQoFpuSQxCDF77dmCcbqw5WiKfuTQiUl9PeyHemnMVtsRGKfN2c0x0BA54HjOyN30Dy86fJhitrhLsW3wIY9PtzFEcXd1rq36cFKfrNp7lRjJzDJ4W8ZCuQY6P3HUM8Eu4fsGytH9WlVmJ1aJGiyPVf1ZAa42yKUnfBUwhFNU1aEtplVeHrQqQvO7tLxyE5Oc8TjRF7sAzQozjVbNyhVlxOmhI45pX4qtBA9y9XrHfYJP9RJaprTsnR24g1pOjxVypzEjSGVEh7EKYWXk7fLllwWRkAb7rG5HSEH5gmcsvbpTNNEsXfcmmyrvvh6i7cfQGPap2XmxjO6VRZg1hkf7yUarltZ1kTdD3pMJRBoPpPijuqB1uA'
hash_md5:              ddc10d9352d0b9d1f050d8df5dbc8338
hash_sha1:             ddd70d64a3f90e04258bec45c10c96d1219fa1c7
hash_sha224:           5fc6b11d18c46e58e4c9ae74c3f7a7d637332a48f389c9060d9f7190
hash_sha3_224:         6d085d22c93c5c3bc08b5c83db9db6a7dc1c50cbdccd31f77b033468
hash_sha256:           f379f3ee9aa4e506ae46ec6c762595fa0f259b4bf81dd0fbfa069418392d817b
hash_sha3_256:         c987e7d150ab2d6a960bbf856fb85091cc4609d001225f31ef4203749aff319a
hash_sha384:           c31f418353aa07f5d81d1024969b89317fd8ef1e169ca5b1e612be81d7f76a703ae879f147377ee2ff252ab120ae114a
hash_sha3_384:         d13b571b42ccd1999662fba78ef29ab41fe491490bb0f81ce46fcd951dd300cedff6aa34aad1bdb13084fd1aa4127e32
hash_sha512:           213a7f0767f4707accb3d4c26087cc2f8aec5fd8a1d3f74087945d78b7a23cfea12a63566ef68e14d0e0c5713a2ce59b7d7ec378303166498ae410da6a5124c8
hash_sha3_512:         c532aca885ae7f905760c311bd52360b800f8aa989d0766da5963dd080873f14aea566a73f9b9e77bbd02d3dc19989d659bd577ce023e1b808f015bad35d3040
hash_blake2b:          93e6cadff9ea155f557d63c84c900c3061eb9c8f33138de0dc9856ffb42624e786462366c4ba022a2b57942f19f6dc37fc8e87f29e310b1d097a34b7bb0a5e3b
hash_blake2s:          e31f10e8c37141e4a507e172906ea9fe691fb2b61283961e6d44767bc7fa5e25

D:\Dropbox\MyProjects\serebo>
```