### You can get precompiled versions from
1. [App release on GitHub](https://github.com/TheBottleCyber/LeviathanBot/releases).
2. [Docker compose file](https://github.com/TheBottleCyber/LeviathanBot/blob/master/docker-compose.yml). You can also want [compile .NET core source code](https://github.com/TheBottleCyber/LeviathanBot) for different platforms.

***

### Docker installation
1. Install Docker for Linux. It will pull .NET Core from the image.
   *  Install Docker Engine: `sh <(curl -fsSL get.docker.com)`
   *  Download and install docker-compose: https://docs.docker.com/compose/install/
2. Pull latest pre-compiled version
   * Create directory where you want hold `docker-compose.yml` file and locate to it
   * Download latest docker-compose file: `curl https://raw.githubusercontent.com/TheBottleCyber/LeviathanBot/master/docker-compose.yml > docker-compose.yml`
   * Run pulling from docker hub: `docker-compose pull`
   * [Make sure you have own `settings.json` file](https://github.com/TheBottleCyber/LeviathanBot/wiki/Configure-settings.json) in `/opt/leviathan/settings.json`
   * Run containers from docker-compose: `docker-compose up -d`

### Linux installation from sources
1. Clone git repository to needed directory: `git clone https://github.com/TheBottleCyber/LeviathanBot.git`
2. Go to source files folder: `cd LeviathanBot`
3. Create settings file from default `cp settings.def.json settings.json` and **[edit it](https://github.com/TheBottleCyber/LeviathanBot/wiki/Configure-settings.json)** to your needs
4. Build from source code: `dotnet publish -c Release -o ./output`
5. Move your `settings.json` file from source code directory to output folder `mv settings.json ./output/settings.json`
6. Locate to output folder and run `dotnet Leviathan.Runner.dll`. Please aware, this running method may not work correctly, it is better to create [linux services](https://medium.com/@benmorel/creating-a-linux-service-with-systemd-611b5c8b91d6) working with [dotnet utility](https://swimburger.net/blog/dotnet/how-to-run-a-dotnet-core-console-app-as-a-service-using-systemd-on-linux)

### Windows installation using precompiled executables
1. Find latest [app release](https://github.com/TheBottleCyber/LeviathanBot/releases) and download with unpacking to folder
2. Locate folder where bot is and create settings file from default `copy settings.def.json settings.json` and **[edit it](https://github.com/TheBottleCyber/LeviathanBot/wiki/Configure-settings.json)** to your needs
3. Run `Leviathan.Runner.exe`. Please aware, this running method may not work correctly, it is better to create **windows services** or using docker installation with **Docker Desktop**