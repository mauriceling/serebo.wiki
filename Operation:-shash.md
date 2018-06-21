**Synopsis:** Generate hash for a data string using SEREBO Black Box - This operation does not insert any records into SEREBO Black Box.

**Usage:** `python serebo.py shash [option]`

where `[option]` can be 

* `dstring`: String to generate hash.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py shash \
--dstring="SEREBO is hosted at https://github.com/mauriceling/serebo" \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py shash \
--dstring="SEREBO is hosted at https://github.com/mauriceling/serebo" \
--bbpath='serebo_blackbox\\blackbox.sdb'

SEREBO Black Box: <serebo_blackbox.sereboDB.SereboDB object at 0x000001D2EF56C160>
Black Box Path:   D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Data String:      SEREBO is hosted at https://github.com/mauriceling/serebo
Data Hash:        dea44078279aae288ed0f77cf73b6d4f:91e2ab13022e5520705d530feb55051c49965c84:5083d0ccd0b7a81035d0dfe851fdf8d8c71430d1a02db25de80f38f5:513e6885d3f963e3eda91a2a7045bf86db44da38c7523419c971fa78:8c4a0b94bbdadd6fbb1abeec6c09ae0527d1d9d93d3f0645d89c5c70dccb44ce:33580d83f4d80a3dbd627fa44c7d7732089d8d975d12b07a47c9054dd2ea27c8:9ee0f6e08a5f849a09fa24a31e74858452f0cc92a9b744ac50ceca164bcaaf6893a4fb0c7a0b605a082d5413c7703064:017dd82d243b26187d99ad390f8efde881f2277243ad12eea652538e6195566c72f05ebb29d2a8b0ab58f3e19db72859:5403f8847173e4ab659b51b32ab7bde02cca2d07923442307fbf189a8bc67bff95e0b4227c65297cbdc4f5a4039d056716e223dbb24e71442c398c8a8470480c:daa4f287bcfb8a1050c6ebedf7fc45d119508f2d0eba099c7bc01921079c70dbf2ff794db92dd966f90d53d7e119f7ef309f2f3609121e41a5353b84b8e498c0:34850bfd998779eb511af7408099dd377ae6d5bb766adb6462c9f29f0e3331fe0e8fe6b4ed1cfe911fe7e45d7d6a5213889f8ac6f3f49f519319cfc7e58deb7b:61c2a14b137c4d3fc835894b105dd7cd0c755fa580063e2b2e4e92bfe6302678

D:\Dropbox\MyProjects\serebo>
```