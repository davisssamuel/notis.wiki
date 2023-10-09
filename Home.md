<!--
This section serves as an entry point for new users. It should provide a quick overview of the app's goals, instructions on how to install and set up the app, and a quick start guide to help users get up and running.
-->


Welcome to the Notis Docs, your go-to resource for comprehensive documentation on the application. Whether you're a new user or a seasoned expert, you'll find valuable information and guides here to help you make the most of the application. Let the side panel navigation be your guide when looking for specific documentation.

# Getting Started
If you do not already have a Nostr Key Pair, there are many options available for creating a key pair in order to use Notis. Any of the following methods will work, but we do recommend using our app's built-in key pair generator.

## Using Notis to Generate a New Key Pair

TODO: implement and document Notis key pair generator

General Idea:
- At login, the user has the option to paste a private key, or generate a new key pair
- If they press `Generate Key Pair`, then a popup will appear with their private key and LOTS OF WARNING REMINDERS telling them to save it or their account is lost
- Once they press `continue` they are automatically logged in to the app and can start using it, but are reminded to edit their profile and add a name a picture

## Using nos2x to Generate a New Key Pair
NOTE: a Chromium-based web browser is required for this step

Install the [nos2x](https://chrome.google.com/webstore/detail/nos2x/kpgefcfmnafjgpblomihpgmejjdanjjp) extension

[nos2x](https://chrome.google.com/webstore/detail/nos2x/kpgefcfmnafjgpblomihpgmejjdanjjp) can be installed like any other Chrome extension. You will need to visit nos2x's options page in order to configure a key pair. This may vary based on browsers, but generally, right-click on the extension icon and click `options`. This will take you to this page: 

<img src="https://github.com/davisssamuel/notis/blob/main/images/options-page.png" alt="Options Page" width="500"/>

Assuming you do not already have key pair, press the `generate`. If you do already have a key pair, paste your private key into the field to the left of `generate`. Click `save` to save the key pair into the extension. Congratulations! You now have a Nostr "account."

NOTE: You do not have change anything in `preferred relays` unless you prefer to use a certain set of relays. We will not delve into this since it is not nescessary for getting started with Nostr.

***

# FAQs

TODO: document FAQs

***

# Technical Notes

## Decoding Keys

Ensure [nostr-tools](https://github.com/nbd-wtf/nostr-tools/tree/master) is installed before proceeding with any of the code examples from these notes.
To install, run
```bun -g install nostr-tools```

### Decoding Keys using [nostr-tools/nip19](https://github.com/nbd-wtf/nostr-tools/blob/master/nip19.ts)
In order to actually use the Nostr protocol to publish and sign notes, keys must be formatted properly. The Bech32 encoding that [NIP-19](https://github.com/nostr-protocol/nips/blob/master/19.md) outlines is not the proper formatting to be used in relays. Relays require the hex string of keys. 
To convert from Bech32 to Hex, do something like the following:
``` javascript
import { nip19 } from 'nostr-tools'
let bechKey = "npub1sqmqhhuhqq7pqlk20kl2nw520nt7h9jlr6ddp27ynmpvuyt7d4uq54lfxp";
let keyObj = nip19.decode(bechKey);
console.log(keyObj)
```
which will output the following object to the console:

``` json
{
    "type": "npub",
    "data": "80360bdf97003c107eca7dbea9ba8a7cd7eb965f1e9ad0abc49ec2ce117e6d78"
}
```
Then obviously, to access the hex version of the key you would just need to access the `data` portion of the object like so:
``` javascript
import { nip19 } from 'nostr-tools'
let bechKey = "npub1sqmqhhuhqq7pqlk20kl2nw520nt7h9jlr6ddp27ynmpvuyt7d4uq54lfxp";
let keyObj = nip19.decode(bechKey);
console.log(keyObj.data)
```
which will output the following string to the console:
```80360bdf97003c107eca7dbea9ba8a7cd7eb965f1e9ad0abc49ec2ce117e6d78```

This method works for all of the following key types:
`nprofile`, `nevent`, `naddr`, `nrelay`, `nsec`, `npub`, `note`

***

## Setting Up a Proxy Server

### Install nginx
Firstly you must ensure nginx is installed. Run this command to do so

```sudo apt install nginx```

### Use systemctl to run the Bun react project
In order for a proxy server to effectively work, there must always be an instance of your Bun app running in the background. This can be done using .service files and systemctl on Ubuntu 22.

Firstly, create a Bun react project

```
bun create react-app [name]
```

This should create a directory named whatever you put in `[name]`

Next, create a .service file to always have the Bun app running

```
sudo nano /lib/systemd/system/[service name].service
```

Here, you can replace `[service name]` with whatever you want your service to be called. In this example, we will call it `notis`

Copy the following lines into the file you just opened

```
[Unit]
Description=Notis Development Webserver
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=1
User=notis
WorkingDirectory=/home/notis/Project/notis/code/frontend
ExecStart=/home/notis/.bun/bin.bun start

[Install]
WantedBy=multi-user.target
```

Note that you may have to change the `User` line to whatever user the Bun application is running on.

To start the service, run the following two commands to (1) enable the service, and (2) automatically start the service when the machine boots up:

```
sudo systemctl start notis
sudo systemctl enable notis
```

Check to make sure the service is running by typing:

```
sudo systemctl status notis
```

Which, if you were successful in the previous steps, should output:

```
● notis.service - Notis Development Webserver
     Loaded: loaded (/lib/systemd/system/notis.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2023-09-25 18:19:31 EDT; 1s ago
   Main PID: 112949 (bun)
      Tasks: 27 (limit: 19089)
     Memory: 123.2M
        CPU: 1.993s
     CGroup: /system.slice/notis.service
             ├─112949 /home/notis/.bun/bin/bun start
             ├─112953 node /home/notis/Project/notis/code/frontend/node_modules/.bin/react-scripts start
             └─112964 /usr/local/bin/node /home/notis/Project/notis/code/frontend/node_modules/react-scripts/scripts/start.js

Sep 25 18:19:31 notis systemd[1]: Started Notis Development Webserver.
Sep 25 18:19:31 notis bun[112949]: $ react-scripts start
Sep 25 18:19:32 notis bun[112964]: (node:112964) [DEP_WEBPACK_DEV_SERVER_ON_AFTER_SETUP_MIDDLEWARE] DeprecationWarning: 'onAfterSetupMiddlewa>
Sep 25 18:19:32 notis bun[112964]: (Use `node --trace-deprecation ...` to show where the warning was created)
Sep 25 18:19:32 notis bun[112964]: (node:112964) [DEP_WEBPACK_DEV_SERVER_ON_BEFORE_SETUP_MIDDLEWARE] DeprecationWarning: 'onBeforeSetupMiddle>
```

NOTE: If you notice the webserver seems outdated, like you are making changes and they are not showing up, run:

```
sudo systemctl restart notis
```

### Use systemctl to set up a nginx proxy server

Assuming nginx is installed, create and edit the following .conf file:

```
sudo nano /etc/nginx/conf.d/notis.conf
```

Copy and paste the following lines into the file:

```
server {
    location / {
        proxy_pass http://localhost:3000/;
    }
}
```

Test the configuration file with:

```
sudo nginx -t
```

If all is well, this should be the output:

```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Similar ot before, you can start up the proxy server using systemctl. Run the following two commands:

```
sudo systemctl start nginx
sudo systemctl enable nginx
```

To ensure the service is up ad running, run:

```
sudo systemctl status nginx
```

The output should be something like:

```
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2023-09-20 14:12:58 EDT; 17min ago
       Docs: man:nginx(8)
    Process: 19201 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process on; (code=exited, s>
    Process: 19202 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (code=exited, status=0/S>
   Main PID: 19203 (nginx)
      Tasks: 17 (limit: 19089)
     Memory: 13.6M
        CPU: 50ms
     CGroup: /system.slice/nginx.service
```

### Visit the server on your browser
Fint the ip address of your machine and visit:
```
http://[your ip]
```

For example:
[`http://163.11.236.128`](http://163.11.236.128)

***

# Relay Implementation
First clone the nostr-rs-relay onto the vm using:  
```
git clone -q https://git.sr.ht/\~gheartsfield/nostr-rs-relay
``` 
Next change to the directory where the nostr-rs-relay was installed to by:  
```
cd nostr-rs-relay
```
Now, we need to set up a container using the DOCKERFILE which can be done using: 
```
docker build -t nostr-rs-relay .
```
That should have created a container for the relay so now the container has to be setup and configured. The nostr-rs-relay uses a sqlite database so a directory for this will need to be created. For example: 
```
mkdir data
```
Once that is done the relay can be run and configured using the following command(s): 
```
sudo docker run -it -p 7000:8080 \ 
--mount src=$(pwd)/config.toml,target=/usr/src/app/config.toml,type=bind \  
--mount src=$(pwd)/data,target=/usr/src/app/db,type=bind \ 
nostr-rs-relay:latest
``` 
Now, the docker should be setup and running properly. 

## DOCKER USEFUL COMMANDS
check running containers: 
```
sudo docker ps
``` 
check all available containers: 
 ```
sudo docker ps -a
```
check the logs of a container: 
```
sudo docker logs [container id]
``` 
stop a container: 
```
sudo docker stop [container id]
``` 
start a container: 
```
sudo docker start [container id]
```
remove a container (the container must not be in use): 
```
sudo docker rm [container id]
```  
# Testing the Relay
## GO installation
GO is needed for NOSCL. To install simply run: 
```  
sudo apt install golang -y
```  

## NOSCL Installation
NOSCL is a command-line NOSTR client that will allow for the relay to be tested easily. To install simply run:
```  
go install github.com/fiatjaf/noscl@latest
```  
## NOSCL Usage
First, navigate to your go folder and then go into the bin folder. This can be done by: 
```
cd go/bin
```
Now, a relay has to be added to the NOSCL application. The example below adds a local host relay running on port 7000:
```  
./noscl relay add ws://localhost:7000
```  
Next, a private key needs to be generated to allow for messages to be sent to relays. This can be done by:
```  
./noscl key-gen
``` 
Now, that a private key has been generated it needs to be set as the usable NOSCL private key:
```   
./noscl setprivate <hex private key>
```  
Everything is now set up so a simple message can be published by running the following command:
```  
./noscl publish "hello world"
``` 

## SQLITE Installation
The nostr-rs-relay uses sqlite3 to store events. To install sqlite3 run:
```  
sudo apt install sqlite3
```  

## Querying the nostr-rs-relay Database
To query the database, go to the directory where the .db output file is located. Then to see everything in the event table run: 
```  
sqlite3 nostr.db 'SELECT * FROM event'
``` 

***

# Research