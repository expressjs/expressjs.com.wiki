> NOTE: This is a working initial draft of this page for easy use during initial discussion. At some point, we'll move it into the repo. 

## Overview
When running Express apps in production, it is helpful to use a "process manager" to:

- Restart the app automatically if it crashes.
- Gain insights into runtime performance and resource consumption.
- Modify settings dynamically to improve performance.
- Control clustering.

A Process Manager is a little bit like an application server: it's a "container" for applications that facilitates deployment and enables you to manage the application at runtime.

The following are the most popular process managers for Express and other Node applications:

- StrongLoop Process Manager
- PM2
- Forever

Here's a brief look at each of these tools.
For a detailed comparison, see http://strong-pm.io/compare/.

## StrongLoop Process Manager

StrongLoop Process Manager (StrongLoop PM) is a production process manager for Node.js applications with built-in load balancing, monitoring, multi-host deployment, and a graphical console.
It enables you to:

- Build, package, and deploy your Node application to a local or remote system.
- View CPU profiles and heap snapshots to optimize performance and diagnose memory leaks.
- Keep processes and clusters alive forever.
- View performance metrics on your application.
- Easily manage multi-host deployments with Nginx integration.
- Unify multiple StrongLoop PMs to a distributed microservices runtime managed from Arc.

You can work with StrongLoop PM using a powerful CLI tool, `slc`, or a graphical tool, Arc.  It's open source, with professional support provided by StrongLoop.

For more information, see http://strong-pm.io/.

Full documentation:

- [Operating Node apps](http://docs.strongloop.com/display/SLC)
- [Using Process Manager](http://docs.strongloop.com/display/SLC/Using+Process+Manager).

### Installation

```
$ [sudo] npm install -g strongloop
```

### Basic use

```
$ cd my-app
$ slc start
```

View status of Process Manager and all deployed apps:
```
$ slc ctl
Service ID: 1
Service Name: my-app
Environment variables:
  No environment variables defined
Instances:
    Version  Agent version  Cluster size
     4.1.13      1.5.14           4
Processes:
        ID      PID   WID  Listening Ports  Tracking objects?  CPU profiling?
    1.1.57692  57692   0
    1.1.57693  57693   1     0.0.0.0:3001
    1.1.57694  57694   2     0.0.0.0:3001
    1.1.57695  57695   3     0.0.0.0:3001
    1.1.57696  57696   4     0.0.0.0:3001
```

List all apps (services) under management:

```
$ slc ctl ls
Id          Name         Scale
 1          my-app       1
```

Stop an app:
```
$ slc ctl stop my-app
```

Restart an app:
```
$ slc ctl restart my-app
```

You can also "soft restart," which gives worker processes a grace period to close existing connections, then restarts the current application:
```
$ slc ctl soft-restart my-app
```

To remove an app from managemenet:

```
$ slc ctl remove my-app
```

## PM2

PM2 is a production process manager for Node.js applications with a built-in load balancer. It allows you to keep applications alive forever, to reload them without downtime and will facilitate common system admin tasks.

For more information, see https://github.com/Unitech/pm2.

### Installation

```
$ [sudo] npm install pm2 -g
```

### Basic use

Starting an app with `pm2` requires the path of the app to be specified. However, stopping, restarting, and deleting requires just the name or the id of the app.

```
$ pm2 start app.js
[PM2] restartProcessId process id 0
[PM2] Process successfully started
┌──────────┬────┬──────┬───────┬────────┬─────────┬────────┬─────────────┬──────────┐
│ App name │ id │ mode │ pid   │ status │ restart │ uptime │ memory      │ watching │
├──────────┼────┼──────┼───────┼────────┼─────────┼────────┼─────────────┼──────────┤
│ my-app   │ 0  │ fork │ 64029 │ online │ 1       │ 0s     │ 17.816 MB   │ disabled │
└──────────┴────┴──────┴───────┴────────┴─────────┴────────┴─────────────┴──────────┘
 Use `pm2 show <id|name>` to get more details about an app

```

Starting an app with `pm2` will immediately send it to the background. You can control the background app from the command line using various `pm2` commands.

Once an app is started with `pm2` it is registered in `pm2`'s list of processes with an id, which makes it possible to manage apps with the same name from different directories on the system, using their ids.

Note that, if more than one app with the same name are running, `pm2` commands will affect all of them. So use ids instead of names to manage the apps, unless your intention is bulk management.

List all running processes:

```
$ pm2 list
```

Stop an app:
```
$ pm2 stop 0
```

Restart an app:
```
$ pm2 restart 0
```

To view detailed information about an app:
```
$ pm2 show 0
```

To remove an app from `pm2`'s registry:

```
$ pm2 delete 0
```

### Monitoring

You can launch `pm2`'s live monitor to visualize the status of various apps using its `monit` command.

```
$ pm2 monit
```

### Logs

To view formatted logs:

```
$ pm2 logs [name | id]
```

To view the raw logs:
```
$ pm2 logs [name | id] --raw
```
To clear the logs:
```
$ pm2 flush [name | id]
```

### Clustering

To use all CPU cores on a server, use the `-i` option with the `max` value to start the apps.

```
$ pm2 start my-app.js -i max
```

## Forever

Forever is a simple CLI tool for ensuring that a given script runs continuously (forever). Its simple interface makes it ideal for running smaller deployments of Node apps and scripts.

For more information, see https://github.com/foreverjs/forever.

### Installation

```
$ [sudo] npm install forever -g
```

### Basic use

To start a script, execute the `forever start` command and specify the path of the script.

```
$ forever start script.js
```

This will run the script in daemon mode (the process will be run in the background).

To run the script attached to the terminal, run the script with `forever` without `start`.

```
$ forever script.js
```

It is a good idea to log `forever`'s and the script's output and error using the logging options `-l`, `-o`, `-e`, as shown this example.

```
$ forever start -l forever.log -o out.log -e err.log script.js
```

To view the list of scripts started by `forever`:

```
$ forever list
```

To stop a script started by `forever` use the `forever stop` command and specify the process index (as listed by the `forever list` command) or the path of the file.

```
$ forever stop 1
```

```
$ forever stop script.js
```

If you want to stop all the scripts started by `forever` use the `forever stopall` command.

```
$ forever stopall
```

Forever has many more options, and it also provides a module for programmatically using the `forever` API. 