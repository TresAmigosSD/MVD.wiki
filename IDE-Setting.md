Cloud 9 Installation
===

[Cloud 9](https://c9.io/) provide a nice open source IDE based on NODE.JS on the back-end and JavaScript/HTML5 on the client.

Install libxml2-dev and git
===========
* Install libxml2-dev 
```shell
$ sudo apt-get install libxml2-dev 
```
* Install git
```shell
$ sudo apt-get install git
```

Install NPM and nodejs
===========
* Download [Node](http://nodejs.org) package of version 0.0.17 which is supported by current Cloud 9 **_while higher version seems not work_**.
```shell
$ wget -c http://nodejs.org/dist/v0.8.17/node-v0.8.17-linux-x64.tar.gz
```
* Unpack package with 
```shell
$ sudo tar -zxvf node-v0.8.17-linux-x64.tar.gz –C /install/path
```
* Configure environment file via ```vim ~/.bashrc``` adding following lines
```shell
export NODE_JS_HOME="/install/path/node-v0.8.17-linux-x64"
export NODE_PATH="/install/path/node-v0.8.17-linux-x64/lib/node_modules"
export PATH="$PATH:$NODE_JS_HOME/bin:$NODE_PATH"
```
Then source the enviroment file via ```$ source ~/.bashrc```

* On Mac OSX, node version management, nvm, will be useful for installing the right version of Node. 
```
$ wget https://raw.github.com/creationix/nvm/master/install.sh
$ ./install.sh
```
Then open a new terminal
```
$ nvm install 0.8
$ nvm use 0.8
```

Install Cloud 9
========
* Download Package
```shell
$ git clone https://github.com/ajaxorg/cloud9.git
```
* Build Cloud 9
```shell
$ cd cloud9
$ npm install
```

Launch Cloud 9
=======
* Start Service
```shell
$ bin/cloud9.sh
```
* Access Via Browser
Point browser to: [http://localhost:3131](http://localhost:3131)