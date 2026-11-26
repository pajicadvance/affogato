### Initial setup

1. Download `server.zip`, put it into a new folder, and extract it there.
2. Run `start.bat` on Windows or `start.sh` on Linux to start the server launcher.
3. The launcher will download all the required files, start the server, then quit and ask you to accept the EULA.
4. Open `eula.txt` in a text editor and change `eula=false` to `eula=true`.
5. Adjust `server.properties` to your liking, and adjust allocated memory by editing `start.bat` or `start.sh` in a text editor. The default allocated RAM is 4 GB.

### Starting the server

Simply run `start.bat` on Windows or `start.sh` on Linux again after the setup is completed to start the server.

### Updating the server

1. Stop the server.
2. Open `modpack-info.json` in a text editor.
3. Change `version_id` to the version of the modpack you want to update to.
4. Start the server launcher again. It will automatically update the modpack files and start the server.