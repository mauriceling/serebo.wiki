**Synopsis:** Insert a text string into SEREBO Black Box

**Usage:** `python serebo.py intext [option]`

where `[option]` can be 

* `message`: Text string to be inserted.
* `description`: (_Optional option_) Explanation string for this entry event. If not given, defaulted to 'NA'.
* `bbpath`: (_Optional option_) Path to SEREBO black box. If not given, defaulted to 'serebo_blackbox\\blackbox.sdb'.

**For example:** 
```
python serebo.py intext \
--message="This is a text message for insertion" \
--description="Texting 1" \
--bbpath='serebo_blackbox\\blackbox.sdb'
```

**Working example:**
```
D:\Dropbox\MyProjects\serebo>python serebo.py intext \
--message="This is a text message for insertion" \
--description="Texting 1" \
--bbpath='serebo_blackbox\\blackbox.sdb'

Insert Text Status ...
SEREBO Black Box: <serebo_blackbox.sereboDB.SereboDB object at 0x000001443142E160>
Black Box Path:   D:\Dropbox\MyProjects\serebo\serebo_blackbox\blackbox.sdb
Date Time Stamp:  2018:6:21:3:44:20:360820
Message:          This is a text message for insertion
Description:      Texting 1:%Cy2RW3B2~
Data Hash:        d584275a0f1c8a0122e3ff88ace9ca0a:f1f8fe226daad8288c812468d0ab2ddc142ef45e:41c493a77435c28be1c1bdc403afcb9bcf2d7fa144c30d946d700c4c:ca2d2fdbd0c27ad03329fc22d70c1fac7826d0b1e79fab57c660a2d4:f004e0117e258a72c478a285452f21231623118d1259ef813b87343f1163c865:e55a79f82dd366cbfe20eb4a8914ac190bea028886dc5b802623b27d2ada1b8d:86febc253dadaa533e87043d317df92def20e80dcf6679521cabe022b0a9b97a2ef7409c3469aced59cee3c57037f468:38179598352a941b1834f9bb8a6b68accc60af8366ed00047a5c801147c4097ea9305189c0489b6ccd5edac9d5390e79:5eb10ab103ef524e677435fd1ac640fda606168a53712ac73c74895c1895973807d094b6f664bb84957bbfb0dda52863d04ee99b7e9a0946bf5fa7c9bb671f48:4b1c34e44d1e3b0a6d949ff9ba6bea16ca29ebf82141f1ac89d8398ff3890a0c26186ca4a43ac24b87e2251bde6acea91201b070eccf440074496e838affa9c7:ec6a6058172d7ec00d24b67d3bf617f61cc3dc3f08a174d1c4f1fa6918c4fdd3ca09b0c6572842855d6f250f52e7e88ec739320c3fe5a1d71232bffef1e3919e:ad2b1e4293fc4a71e11b69725ad291a70d156f8d6bf1546dec298fa040183f90

D:\Dropbox\MyProjects\serebo>
```