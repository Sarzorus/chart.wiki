# Current Setup
This was originally run on ubuntu 22.04 in gcloud but my personal server has migrated to a Kubernetes instance. 

Currently, I do not have instructions for setting up a Kubernetes instance or running the docker image. 

Below is the original setup instructions I used with my gcloud compute server that had a static IP address and was already associated with my URL.

# Original Setup Instructions

The server used to be setup with NGINX so that www.aiogames.com/chart will access the node application.
This allows NGINX to handle the certificate (allowing https without much configuration.)

It is suggested to setup a sudo user with a certificate for logging in to make remote access easier.

First we install nginx

$ sudo apt install nginx

Then on following the lets-encrypt guide we setup CertBot
see  https://certbot.eff.org/lets-encrypt/ubuntufocal-nginx

Setup to only allow https for security.

Finally we setup the http redirect:

$ cd /etc/nginx/servers_enabled
# Use whatever editor you prefer.
$ vim default

In the server section for ssl under the "location /" block 
add the following.

    #Section to enable node application chart on port 3000 
    location /chart {
            proxy_pass http://localhost:3000/; #The trailing / matters it node run as if called from / instead of /chart
    }

Install dependencies ass seen below. 

$ sudo apt install git
$ sudo apt install node
$ sudo apt install npm

Setup deploy keys for github if you have pulled this project and made it private. 
Or if you want to.

In a directory of your choosing, (I use ~/)
git clone git@github.com:Sarzorus/chart.git

Finally you may start and test the application 
Restart nginx if you haven't already since the changes.
$ sudo systemctl reload nginx

start the application in the background. 
$ cd chart
$ chmod +x Deployment/localRun.sh
$ ./Deployment/localRun.sh &