# Steps to set up the plugin
## Add configurations
1. Check the **newrelic.template.json** file under /config directory and change relevant parameters according to your configuration settings.
2. Rename (or create a new file) the file as **newrelic.json** and save it to **/config** directory.

## Build the plugin
1. Run `ant di``st` 
2. You can find the created build under /dist directory (as a tar.gz compression)

## Run Jar

java -jar plugin.jar

## Run plugin as a service
### Option 1 - using nohup 
`nohup java -jar /web/server.jar &`
### Option 2 - run as a system service
Use one of the followings to run the plugin as a background service <br>
[systemd](https://www.freedesktop.org/wiki/Software/systemd/)<br>
[upstart](http://upstart.ubuntu.com/)<br>
[monit](https://mmonit.com/monit/)<br>
[runit](http://smarden.org/runit/)<br>