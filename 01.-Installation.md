## Installing node:

Use nvm (node version manager) from https://github.com/creationix/nvm. Follow the installation instructions. To update nvm, you can just reinstall it again, but I don't think it needs updating that often.

The most important commands are:
```
nvm install node         # install latest node version (node refers to latest version)
nvm alias default node   # use the latest version on any new shell
nvm list                 # list installed versions
nvm use v8.0.0           # use a version of node
nvm uninstall v8.0.0     # uninstall a node version
```

## Installing npm, yarn and additional packages:

npm and yarn are package managers which are used to install/track the packages used in the project. 
```
npm install -g npm 
npm install -g yarn
npm install -g create-react-app    # used to quickly set up a react project
```
