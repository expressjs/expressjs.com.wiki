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

Forever is a simple CLI tool for ensuring that a given script runs continuously (forever).

_Call to action for additional submissions with PRs_