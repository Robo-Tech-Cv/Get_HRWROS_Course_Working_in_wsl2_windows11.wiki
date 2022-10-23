# Follow these steps in your wsl terminal
1. Install OpenSSH server inside the Linux distro in WSL: `$ sudo apt install openssh-server`.

2. Edit `$ nano /etc/ssh/sshd_config`. Ensure that "X11Forwarding yes" is enabled (or uncommented).

3. Determine the IP address of your Linux distro in WSL2 `$ ifconfig` (might need to install this with: `$ sudo apt install net-tools`).

4. Download MobaXterm from [Link](https://mobaxterm.mobatek.net/download.html) and install it on windows.

5. 

4. ssh into Linux distro in WSL2 with MobaXterm(a separate software) on the same computer. This will generate a ~/.Xauthority file.

5. In the MobaXterm login "echo $DISPLAY" to determine the environmental variable.

Back to WSL2, export these two variables in your terminal (perhaps, they can be added to a wrapper script)

export LIBGL_ALWAYS_INDIRECT=1
export DISPLAY=localhost:10.0
The variable for DISPLAY is based on the result of step 5.

The display of singularity should work now.