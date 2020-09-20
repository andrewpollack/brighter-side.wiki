# AWS EC2
For our backend access purposes, we opted to have AWS EC2 servers running Ubuntu 18.04 LTS. AWS EC2 servers allow deployment of backend services that can be connected to the frontend of any device. Although most connection information will be private (such as `ssh` addresses), this section will cover general setup and server maintenance for development.

**Note:** To gain permission access to the AWS EC2 servers, get in contact with BrighterSide.  Image below has many parts censored as to not leak permissions.

<p align="center">
<img src="https://github.com/andrewpollack/brighter-side/blob/master/docs/onboarding/AWSDashboard.jpg?raw=true" alt="Image of AWS Dashboard" width="960" height="540">
</p>

## General Server Etiquette/Workflow
- To preserve server stability, the server will be running the current `master` branch.
- Similarly, updating should be kept to a minimum, and all updates should be communicated with the team.
- Direct `ssh` access of the server requires setup and usage of private keys, so for simplicity sake, it makes most sense to have fewer people involved in server maintenance.

## Starting Server
To start the server, once `ssh`'d into the AWS cluster, issue the following commands:
  - `cd /var/www/BrighterSide/src/backend/`
  - `pm2 start server.js; sudo service nginx stop && sudo service nginx start` 
  - `pm2 show 0`
If all goes well, the console will print out the server status as running, and you may exit the `ssh` instance.

## Stopping Server
In general, look to only issue “stop” of server instance 
- `pm2 stop`
Rebooting instance shouldn’t be too necessary, as stopping the server instance should be sufficient.

## Updating Server
To update the server, pull the most recent version of the `master` branch of BrighterSide using command:
- `sudo git pull`
**Note:** Be sure to notify the group when updates are made, as this can greatly alter the outcomes of various API calls

