Welcome to the Get_HRWROS_Course_Working_in_wsl2_windows11 wiki!
***

# First Step:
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