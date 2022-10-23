# Get GUI apps working in the course terminal
## Follow these steps in your wsl terminal
1. Install OpenSSH server inside the Linux distro in WSL: `$ sudo apt install openssh-server`.

2. Edit `$ nano /etc/ssh/sshd_config`. Ensure that "X11Forwarding yes" is enabled (or uncommented).

3. Determine the IP address of your Linux distro in WSL2 `$ ifconfig` (might need to install this with: `$ sudo apt install net-tools`).

4. Download MobaXterm from [Link](https://mobaxterm.mobatek.net/download.html) and install it on windows.

* once you open it, it should look something like this
![](https://github.com/Robo-Tech-Cv/Get_HRWROS_Course_Working_in_wsl2_windows11/blob/main/mobaxterm.png)

5. Double tap on your ubuntu18.04 machine.

6. Type `$ echo $DISPLAY`.

* It should look something like that
![](https://github.com/Robo-Tech-Cv/Get_HRWROS_Course_Working_in_wsl2_windows11/blob/main/echo_display.png)

* This will generate a ~/.Xauthority file which is needed to run the GUI apps from the course environment terminal.

7. type `$ echo "export LIBGL_ALWAYS_INDIRECT=1" >> ~/.bashrc`

8. type `$ echo "export DISPLAY=<the-ip-from-mobaxterm>" >> ~/.bashrc`
* Note: The variable for DISPLAY is based on the result of step 6.

* Note: you may need to run this every time you restart wsl 
`$ export LIBGL_ALWAYS_INDIRECT=1`
`$ export DISPLAY=<the-ip-from-mobaxterm>`

That is it everything should work now 👍 