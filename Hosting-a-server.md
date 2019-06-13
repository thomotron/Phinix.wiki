# Hosting a server
## What you'll need
1. A copy of [PhinixServer.zip](https://github.com/PhinixTeam/Phinix/releases/latest)
2. Somewhere to host the server
3. (Mac/Linux users only) an installation of [Mono](https://www.mono-project.com/download/stable/)

## Setting up
1. Download and extract `PhinixServer.zip` to the place you want to host it from
2. Open the `PhinixServer` directory
3. (Optional) Open `server.conf` with a text editor and edit it to your liking  
**NOTE:** The default server config should be fine for most people, but it is recommended you look through them anyway.  
4. Forward port 16200 through your router and/or firewall
5. Run `PhinixServer.exe`  
**MAC/LINUX:** Use Mono to start the server like this: `mono PhinixServer.exe`
6. Close the server by typing `exit` and pressing enter