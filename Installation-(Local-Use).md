> ℹ️ All commands are run on the terminal on Linux (Debian Based) and MacOS, and in PowerShell on Windows.
### Prerequisites
* Docker | Linux: `sudo apt install docker.io`; [Windows](https://desktop.docker.com/win/stable/amd64/Docker%20Desktop%20Installer.exe); [MacOS](https://docs.docker.com/desktop/mac/install/)

# Pre-built
### Prerequisites
* Pulled Image | `docker pull onionz/apache2:latest`

[Now proceed to the installation](#install)

# Build
### Prerequisites
* Git | Linux: `sudo apt install git`; [Windows](https://git-scm.com/download/win); MacOS: `brew install git`

1. `mkdir /host`
2. `git clone https://github.com/d-a-s-h-o/tor-droplet-hosting.git /host`
3. `cd /host/docker`
4. `docker build -t onionz/apache2 .`

**You must include the `.` and the space before it at the end. The build should take between 3-15 minutes.**

[Now proceed to the installation](#install)


# Install
Pre-req. These require you to be root. Run `sudo su` to become root.
1. `cp /host/app.sh /usr/bin/ddd`
2. `chmod +x /usr/bin/ddd`
3. `ddd -n dashed_droplet`
4. The public URL is where your site is visible. The private URL is where you can make edits and upload files to your website. Your droplet will run until you turn off the docker daemon, essentially until you power off your PC.
5. Ignore the database password as that is only for cloud droplets.
