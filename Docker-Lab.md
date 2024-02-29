Network config for Ubuntu system.

![image](https://github.com/HarryNChamp/SYS-265/assets/112408779/23600688-fec2-477e-8596-6290e5033f6c)

sudo vi /etc/hostname will allow us to change the hostname of the system on ubuntu.

One Liner for Chrome installation:
`$Path = $env:TEMP; $Installer = 'chrome_installer.exe'; Invoke-WebRequest -Uri 'http://dl.google.com/chrome/install/375.126/chrome_installer.exe' -OutFile $Path\$Installer; Start-Process -FilePath $Path\$Installer -Args '/silent /install' -Verb RunAs -Wait; Remove-Item -Path $Path\$Installer`

-Pulled from https://gist.github.com/timothywarner/5de320a3c648bd9346af8cdbd4db8d14

Resources used to download docker were as such:
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

WordPress password: HarryPressChamp26
