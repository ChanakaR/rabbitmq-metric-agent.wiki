# Steps to build the plugin
## Requirements
1. Java > 1.6
2. Ant
3. Valid [New Relic](https://newrelic.com/) account
4. License key from new relic account

## Step 1 - Get a clone
Get a clone from [https://github.com/ChanakaR/rabbitmq-metric-agent.git](https://github.com/ChanakaR/rabbitmq-metric-agent.git).<br>
`git clone https://github.com/ChanakaR/rabbitmq-metric-agent.git` (or direct download the project as a zip)

## Step 2 - Add configration files
1. Check the **newrelic.template.json** file under **/config** directory and change relevant parameters according to your configuration settings.
```
{
  "license_key": "YOUR_LICENSE_KEY_HERE",
  "log_level": "info",
  "log_file_name": "newrelic_plugin.log",
  "log_file_path": "logs"
}
```
2. Rename (or create a new file) the file as **newrelic.json** and save it to **/config** directory.
3. Add agent configurations to plugin.json file. (Check plugin.template.json for sample configurations)
```
{
  "agents": [
    {
      "name" : "AGENT_NAME",
      "host" : "RABBITMQ_HOST",
      "username" : "RABBITMQ_USER",
      "password" : "RABBITMQ_PASSWORD"
    }
  ]
}
```
Here Rabbitmq user should be a user with atleast monitoring privilege. you can define multiple agents as follows,
```
{
  "agents": [
    {
      "name" : "AGENT_ONE",
      "host" : "RABBITMQ_HOST_ONE",
      "username" : "RABBITMQ_USER",
      "password" : "RABBITMQ_PASSWORD"
    },
    {
      "name" : "AGENT_TWO",
      "host" : "RABBITMQ_HOST_TWO",
      "username" : "RABBITMQ_USER",
      "password" : "RABBITMQ_PASSWORD"
    }
  ]
}
```
## Step 3 - Build the plugin
You need Ant to create the jar.
1. Run `ant dist`. This will create a tar.gz compressed file under **/dist** directory.
2. Extract the tar.gz compressed file any where you want.

## Step 4 - Run the plugin
Make sure your **/config** directory and **plugin.jar** are in the same directory and also all the configurations are correct. In order to start the plugin agent run
`java -jar plugin.jar`.
This will run jar in foreground.
## Step 5 - [Optional] Run plugin as a service
### Option 1 - using nohup 
`nohup java -jar /web/server.jar &` . Output will be writen to nohup.out file (check `tail -f nohup.out`). 
### Option 2 - run as a system service
Use one of the following eternal services to run the plugin as a background service <br>
* [systemd](https://www.freedesktop.org/wiki/Software/systemd/)
* [upstart](http://upstart.ubuntu.com/)
* [monit](https://mmonit.com/monit/)
* [runit](http://smarden.org/runit/)

**Example** : running jar as a service using **_systemd_**
1. Create a file under /etc/systemd/system (This may change according to your environment) called SERVICE_NAME.service
2. Add following content
```
[Unit]
Description=Description for service
After=SERVICE_NAME.service

[Service]
PIDFile=/path/t0/pid_file/pid_file_name.pid
ExecStart=/usr/bin/java -Xmx128m "-Dnewrelic.platform.config.dir=/path/to/plugin/config" -jar "path/to/plugin/jar"
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```
Now you can start, stop, restart service using following commands
```
systemctl start SERVICE_NAME.service # starts the service
systemctl enable SERVICE_NAME.service # auto starts the service
systemctl disable SERVICE_NAME.service # stops autostart
systemctl stop SERVICE_NAME.service # stops the service
systemctl restart SERVICE_NAME.service # restarts the service
systemctl status SERVICE_NAME.service # check status of the service
```
***
## References
1. [https://github.com/newrelic-platform/metrics_publish_java](https://github.com/newrelic-platform/metrics_publish_java)
2. [https://github.com/newrelic-platform/newrelic_java_wikipedia_plugin](https://github.com/newrelic-platform/newrelic_java_wikipedia_plugin)