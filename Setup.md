# Current Setup

This was originally run on ubuntu 22.04 in Google Cloud. but my personal server has migrated to a Kubernetes instance, and I haven't had time to update it to include this application so it is currently not live.

When I add it to my cluster I will provide a docker image and a default Kubernetes configuration. Until then I simply call `./Deployment.localrun.sh` from the top level project directory. If the executable flag is enabled, npm is installed, and node is installed then this should start the application on the port 3000.

Currently, I've added some install scripts for installing these dependencies and started to work on setting up the Postgres database. However, these are currently unused, and while they may help you get setup with a similar environment if you are running Ubuntu 22.10 I would recommend just installing the mentioned versions however you would like. 


