# Steps to set up the plugin
## Requirements
1. Java > 1.6
2. Valid [New Relic](https://newrelic.com/) account

## Add configurations
1. Get a clone from [https://github.com/ChanakaR/rabbitmq-metric-agent.git](https://github.com/ChanakaR/rabbitmq-metric-agent.git).<br>
`git clone https://github.com/ChanakaR/rabbitmq-metric-agent.git`
2. Check the **newrelic.template.json** file under **/config** directory and change relevant parameters according to your configuration settings.
3. Rename (or create a new file) the file as **newrelic.json** and save it to **/config** directory.

## Build the plugin
1. Run `ant dist` 
2. You can find the created build under **/dist** directory (as a tar.gz compression)
3. extract the created plugin

## Run Jar
make sure your **/config** directory and **plugin.jar** are in the same directory
`java -jar plugin.jar`

## Run plugin as a service
### Option 1 - using nohup 
`nohup java -jar /web/server.jar &`
### Option 2 - run as a system service
Use one of the followings to run the plugin as a background service <br>
* [systemd](https://www.freedesktop.org/wiki/Software/systemd/)
* [upstart](http://upstart.ubuntu.com/)
* [monit](https://mmonit.com/monit/)
* [runit](http://smarden.org/runit/)

# References
1. [https://github.com/newrelic-platform/metrics_publish_java](https://github.com/newrelic-platform/metrics_publish_java)
2. [https://github.com/newrelic-platform/newrelic_java_wikipedia_plugin](https://github.com/newrelic-platform/newrelic_java_wikipedia_plugin)