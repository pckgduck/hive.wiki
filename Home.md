***
xrandr --output HDMI-A-0 --mode 1920x1080
***

**Project Hash**

40ac2033635442917d136c044be584eab3d2abf1

***
**WRITE DISK IMAGE**

`dd if=hive-xxx.img of=/dev/sdb bs=10M status=progress`
***
**INSTALL CHROME**

`wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add - && echo 'deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main' | sudo tee /etc/apt/sources.list.d/google-chrome.list && apt-get update && apt-get install google-chrome-stable`

***
**INSTALL TELEGRAM**

`apt install software-properties-common && add-apt-repository ppa:atareao/telegram && apt update && apt install telegram`

`/opt/telegram/Telegram`
***
**INSTALL VIM, GIT, URXVT**

`apt-get install vim && apt-get install git && apt-get install rxvt-unicode`

xrdb -merge ~/.Xresources
***

