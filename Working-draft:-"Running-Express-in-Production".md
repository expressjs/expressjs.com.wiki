> NOTE: This is a working initial draft of this page for easy use during initial discussion. At some point, we'll move it into the repo. 

## Overview
When running Express in production like any other Node application, it is highly recommended to utilize tooling to help manage the application's runtime often referred to as "process managers".  Some of the benefits for using these process managers are to be able to restart Express automatically if it crashes, get insight into its runtime performance and characteristics and change them dynamically.

The following are popular and recommended process managers to run Express and other Node applications:

## StrongLoop Process Manager

StrongLoop Process Manager (StrongLoop PM) is a production process manager for Node.js applications with built-in load balancing, monitoring, multi-host deployment, and a graphical console.
It enables you to:

- Build, package, and deploy your Node application to a local or remote system.
- View CPU profiles and heap snapshots to optimize performance and diagnose memory leaks.
- Keep processes and clusters alive forever.
- View performance metrics on your application.
- Easily manage multi-host deployments with Nginx integration.

You can work with StrongLoop PM using a powerful CLI tool, `slc`, or a graphical tool, Arc.  It's an open source, with professional support provided by StrongLoop.

For more information, see http://strong-pm.io/.

## PM2

PM2 is a production process manager for Node.js applications with a built-in load balancer. It allows you to keep applications alive forever, to reload them without downtime and will facilitate common system admin tasks.

For more information, see https://github.com/Unitech/pm2.

## Forever

Forever is a simple CLI tool for ensuring that a given script runs continuously (forever). Its simple interface makes it ideal for running smaller deployments of Node apps and scripts.

**Installation**

```
$ [sudo] npm install forever -g
```

**Basic Usage**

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

**Documentation**

Forever has many more options, and it also provides a module for programmatically using the `forever` API. For more details, refer https://github.com/foreverjs/forever.