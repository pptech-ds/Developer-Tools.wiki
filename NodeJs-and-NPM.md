# Installation
```console
sudo apt-get update
sudo apt-get install nodejs npm

sudo ln -s /usr/bin/nodejs /usr/local/bin/node
sudo ln -s /usr/bin/npm /usr/local/bin/npm

cd /tmp/
wget -qO- https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt install -y nodejs
```

# Init a new project
```console
npm init vite-app <project_name>
```