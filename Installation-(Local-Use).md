> ℹ️ All commands are run on the terminal on Linux (Debian Based) and MacOS, and in PowerShell on Windows.
### Prerequisites
* Docker | Linux: `sudo apt install docker.io`; [Windows](https://desktop.docker.com/win/stable/amd64/Docker%20Desktop%20Installer.exe); [MacOS](https://docs.docker.com/desktop/mac/install/)

# Pre-built
### Prerequisites
* Pulled Image | `docker pull thenullnetwork/torhost:latest`

[Now proceed to the installation](#install)

# Build
### Prerequisites
* Git | Linux: `sudo apt install git`; [Windows](https://git-scm.com/download/win); MacOS: `brew install git`

1. `mkdir /host`
2. `git clone https://github.com/d-a-s-h-o/tor-droplet-hosting.git /host`
3. `cd /host/docker`
4. `docker build -t thenullnetwork/torhost:latest .`

**You must include the `.` and the space before it at the end. The build should take between 1-5 minutes.**

[Now proceed to the installation](#install)


# Install
1. `docker run --restart unless-stopped -h torhost --name torhost -p 8080:80 -p 7662:7662 -p 222:22 -p 224:24 -p 4200:4200 thenullnetwork/torhost:latest`
2. `docker exec -it torhost bash`
3. `./setup` (You can safely ignore those errors)
4. Fill in all the appropriate information, putting `minnty` as the password for the jack and root account (explanation on how to change it later is included), and filling in your database details as appropriate (if they already exist). If you don't have a database already, you can create one inside your droplet.
5. `cat public.url` to get your public url for your hidden service. There you will find a link to your private url, where you can make edits and upload files to your website. Your droplet will run until you turn off the docker daemon, essentially until you power off your PC.

