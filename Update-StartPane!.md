## Update StartPanel
1. Login to the server running the panel via SSH.
2. Run `sudo apt update && apt install curl -y` to make sure that everything is installed to run the update script.
3. Choose the version you want to update to and run that command.

Edge: For testing and development, not for production sites. (Direct from GitHub repository)
> bash <(curl -s http://startpanel.pw/script/update-panel-edge.txt)