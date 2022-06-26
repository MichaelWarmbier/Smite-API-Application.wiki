
## Installing Node

To run this application, you first need to have **Nodejs** installed. You can install Node by visiting [its website](https://nodejs.org/en/download/) or by using the following commands on Linux Operating Systems:

### Windows

Visit the [Node.js website](https://nodejs.org/en/download/) and download the installer.

### Debian Linux

```
sudo apt install nodejs
sudo apt install npm
sudo apt install npx
```

### Arch Linux

```
pacman -S nodejs npm npx
```

CentOs, Fedora and Red Hat Linux

```
dnf module list nodejs // list streams
dnf module install nodejs:<stream>
```

## Installing Smite API Application

Run the following commands after having nodejs, npm and npx installed:

```
npm install -g smite-api-app
npx smite-api-app
```

## Running on Replit

Visit the [Replit version](https://replit.com/@Kirbout/Smite-API-Application) to access the application from the browser.<br>
**Note**: Saved download paths or credentials will not be permanent through Replit unless you fork it yourself.