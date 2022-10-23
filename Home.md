# Welcome to the *Get_HRWROS_Course_Working_in_wsl2_windows11* wiki!
In this wiki we will learn how to get hrwros working on wsl2,
<br>
Link for course [Course Link](https://learning.edx.org/course/course-v1:DelftX+ROS1x+1T2021/home).<br>
To follow along this tutorial you need :
* Windows 11
* wsl2 installed
* Ubuntu 18.04 installed on wsl ***(other ubuntu versions should work but it is not tested)***
***
# Tutorial Contents: 
## First Step (Creating the exactable file for the course terminal):
goto page [Creating the exactable file for the course terminal]()



Create a file called `start_hrwros`

# Second Step:
`nano start_hrwros` and paste this text

```
#!/bin/bash
/bin/mkdir -p /tmp/hrwros_run/dconf && XDG_RUNTIME_DIR=/tmp/hrwros_run /usr/bin/singularity shell -p <location-to-file>/hrwros-21.sif
```
Note: <br>
> change `<location-to-file>` to the path to the hrwros-21.sif file

# Third Step:
`chmod u+x start_hrwros`

# Forth Step:
to run the environment type `./start_hrwros`