### Introduction
Starting with Signal K(SK) server version 1.41.0 the recommended Node.js version is 16. [16 is the active LTS](https://nodejs.org/en/about/releases/) (Long Term Support) version in Jan 2022, with End of Life set at 2024-04-30. Node 10 is past its end of life and won't receive any (security) updates.

While the server proper still works as of 1/2022 with Node 10 we recommend updating to Node 16. Node version update requires reinstalling the server and **the plugins** that have dependencies with native extensions **need to be reinstalled to be compatible with a newer Node major version**.

The best way to upgrade, to Node.js 16, is to start from scratch with a new OS and doing a new SK install, but with some fixes, described below, an existing installation can hopefully be upgraded.

If using a Raspberry Pi(RPi) please use Buster OS ! The newest OS, Bullseye, is not fully tested.


### Backup
It's highly recommended that you have a backup. [This blogpost](https://pysselilivet.blogspot.com/2017/11/rpi-clone-raspberry-boot-disk.html) describes how to create a bootable copy of your existing installation. The method can also be used to create a bootable SSD or USB drive.

### How to update Node and SK under Raspberry OS
In a terminal/ssh session issue the following

    sudo apt update
    curl -sL https://deb.nodesource.com/setup_16.x | sudo -E bash -
    sudo apt-get install -y nodejs
    sudo npm install -g npm@latest

Use the following command to check the install
    
    node -v && npm -v

which will report, something like, `v16.13.2, 8.3.1` which are the versions of "node" and "npm"

The SK server is updated via [SK dashboard ](https://github.com/SignalK/signalk-server/blob/master/raspberry_pi_installation.md#update-signal-k-node-server) or issue the command

    sudo npm install -g signalk-server

There will be some warnings shown but no errors should occur.

### Check the SK install

In a browser use the SK Dashboard to check if it's working. In the box "Connection & Plugin Status" below column "Last Error" red text will report an error.

### Easy way: wipe & reinstall plugins

- delete or rename ~/.signalk/node_modules so that all previous plugin code is not accessible
- run `npm install` in `~/.signalk/` to reinstall all plugins

### Correct errors
Probably some plugin errors will occur and they are due to the Node upgrade. These plugins must be reinstalled.
The plugin with the error will not be visible in the "Appstore => Installed" so we have to uninstall manually.

**Uninstall example**. 

As an example the `@signalk/charts-plugin` will stop working due to a SQL change i Node 16. So to uninstall this plugin position yourself in the `.signalk` directory with `cd ~/.signalk` and then command

    sudo npm uninstall @signalk/charts-plugin

and then reinstall the plugin again from the Appstore.

**Serial ports**. 

Other plugins that will fail are the ones using serial ports for example `@signalk/vedirect-serial-usb`

**@signalk/signalk-node-red**. 

If you are using Node-Red please update to the latest version and be aware of that nodes that use serial ports have to be reinstalled/upgraded. As an example the node `node-red-node-serialport`.

**node' was compiled against a different Node.js version**

In some cases reinstalling the plugins didn't work and the above error was shown. [Please test with rename](https://signalk-dev.slack.com/archives/C02EMP1RF/p1643137199585719?thread_ts=1643053841.106100&cid=C02EMP1RF) `/home/pi/.signalk/node_modules/` and then run `npm install` in `/home/pi/.signalk/`.

This will install all the plugins, and their dependencies, in `/home/pi/.signalk/package.json`.

**Other errors**. 

It could also be that the failed plugin is not updated to use Node 16 and therefore you have to contact the developer. In Appstore at every plugin line there is "I" which you can click on. This will take to the NPM website and at the right you will find "Repository". Click on that link and at Github create an issue.

### After upgrading to Node 16  
Under Linux, depending on the migration method, the location of the `node` binary may change. It can be located at `/usr/bin/node` or `/usr/local/bin/node` and sometimes both.  
Check the contents of the PATH variable and which version of `node` it will use first. If possible clean it up so that you only have one.  

If some warnings appear during the Signal K server update, the messages below do not prevent the server from working properly.  

- npm WARN deprecated core-js@2.6.12: core-js@<3.4 is no longer maintained and not recommended for usage due to the number of issues. Because of the V8 engine whims, feature detection in old core-js versions could cause a slowdown up to 100x even if nothing is polyfilled. Please, upgrade your dependencies to the actual version of core-js.

### Plugin details

- Node-RED: starting with v2.12.0 uses Node-RED v2 that is no longer supported on Node 10
