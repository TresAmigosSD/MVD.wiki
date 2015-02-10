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
* Download [Node](http://nodejs.org) package of version 0.8.17 which is supported by current Cloud 9 **_while higher version seems not work_**.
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

Scala Supporting
=======
* Add Scala Runner
```shell
$ mkdir plugins-server/cloud9.run.scala
$ sed 's/python/scala/g' plugins-server/cloud9.run.python/package.json>plugins-server/cloud9.run.scala/package.json
$ sed 's/python/scala/g' plugins-server/cloud9.run.python/python-plugin.js>plugins-server/cloud9.run.scala/scala-plugin.js
$ sed 's/python/scala/g' plugins-server/cloud9.run.python/python-runner.js>plugins-server/cloud9.run.scala/scala-runner.js
```
* Add Scala Runtime Module for the Cloud9 IDE
```shell
$ mkdir plugins-server/cloud9.ide.run-scala
$ sed 's/python/scala/g' plugins-server/cloud9.ide.run-python/package.json>plugins-server/cloud9.ide.run-scala/package.json
$ ssed 's/python/scala/g' plugins-server/cloud9.ide.run-python/run-python.js>plugins-server/cloud9.ide.run-scala/run-scala.js
```
* Add Runner Detector for Scala
```shell
$ cd plugins-client/ext.noderunner
$ patch<noderunner.patch
$ cd -
```
with following contents in ```noderunner.patch```
```
--- noderunner.js	2015-02-10 01:38:18.202095798 -0800
+++ noderunner.js_new	2015-02-09 23:36:00.250794212 -0800
@@ -191,6 +191,9 @@
         if (path.match(/\.rb$/))
             return "ruby";
 
+        if (path.match(/\.scala$/))
+            return "scala";
+
         return "node";
     }
 });

```
* Enable the Scala Runtime
```shell
$ cd configs
$ patch<default.patch
$ cd -
```
with following contents in ```default.patch```
```
--- default.js  2015-02-10 01:00:15.693991612 -0800
+++ default_new.js  2015-02-10 01:00:15.693991612 -0800
@@ -198,6 +198,7 @@
     "./cloud9.run.npmnode",
     "./cloud9.run.ruby",
     "./cloud9.run.python",
+    "./cloud9.run.scala",//scala
     "./cloud9.run.apache",
     "./cloud9.run.php",
     "architect/plugins/architect.log",
@@ -214,10 +215,12 @@
         allowShell: true
     },
     "./cloud9.ide.run-python",
+    "./cloud9.ide.run-scala",//scala
     "./cloud9.ide.run-apache",
     "./cloud9.ide.run-ruby",
     "./cloud9.ide.run-php",
     "./cloud9.run.python",
+    "./cloud9.run.scala",//scala
     "./cloud9.ide.revisions",
     {
         packagePath: "./cloud9.ide.settings",
```
* Add Scala As an Config option
```shell
$ cd plugins-client/ext.runpanel
$ patch<pannel.patch
$ cd -
```
with following contents in ```pannel.patch```
```
--- runpanel.xml	2015-02-09 23:13:11.226332724 -0800
+++ runpanel.xml_new	2015-02-09 23:02:30.933205000 -0800
@@ -106,6 +106,7 @@
                                 <element caption="PHP CLI" value="php" />
                                 <element caption="Python" value="python" />
                                 <element caption="Ruby" value="ruby" />
+                                <element caption="Scala" value="scala" />
                             </data>
                         </a:model>
                     </a:hbox>
```