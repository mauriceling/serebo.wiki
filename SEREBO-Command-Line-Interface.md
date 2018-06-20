In the same spirit of command line git, all operations on SEREBO are accessible via a common command line interface (CLI). The CLI is implemented with the help of [Python Fire](https://github.com/google/python-fire) library; hence, only available for [Python 3](https://www.python.org/downloads/).

The CLI is serebo.py file and takes the general command format of

`python serebo.py [operation] <options>`

`[operations]` can be classified as 
* [[SEREBO Black Box Operations]]
* [[SEREBO Notary Operations]]
* [[Audit Operations]]

where each operation has its own set of `<options>`.