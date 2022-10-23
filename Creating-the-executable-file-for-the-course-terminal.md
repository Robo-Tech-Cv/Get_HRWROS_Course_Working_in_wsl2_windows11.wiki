# Creating the executable 
* Create a file called `$ touch start_hrwros`
* `$ nano start_hrwros` and paste this text
```
#!/bin/bash
/bin/mkdir -p /tmp/hrwros_run/dconf && XDG_RUNTIME_DIR=/tmp/hrwros_run /usr/bin/singularity shell -p <location-to-file>/hrwros-21.sif
```
* Note:
* > change `<location-to-file>` to the path to the hrwros-21.sif file
* `$ chmod u+x start_hrwros`
* To run the environment type `$ ./start_hrwros`