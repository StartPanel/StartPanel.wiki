# How to install StartPanel
## Requirements
* Fresh Ubuntu 16.04 install
* Root (sudo) access
* SSH Client
## Quick Install
1. Run ``sudo apt update && apt install curl -y`` in SSH to update and install the required components for running the installer.
2. Then, download the download and run the auto-installer with ``bash <(curl -s https://startpanel.github.io/script/install.txt)``.
3. Let the auto-installer run and answer the prompts when they appear. When the phpMyAdmin starts installing make sure choose Apache for the web server type.
4. Once the auto-installer is done, login to phpMyAdmin at `http://your_server_ip/phpmyadmin/ and login with the username `root` and the MySQL password. Once you are in create a database called `startpanel` or whatever you want to call it.
5. Now go to `http://your_server_ip:4041` and you can finish the installer there.