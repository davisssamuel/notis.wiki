This section is dedicated to explaining how to use the app. It can include information on basic usage, advanced features, examples, and common use cases. Essentially, it guides users on how to make the most out of the app's functionalities.

<!--
- Basic Usage: Simple examples and explanations of the fundamental features.
- Advanced Features: In-depth information on advanced functionalities and capabilities.
- Examples and Code Snippets: Code samples to illustrate usage scenarios and best practices.
- Common Use Cases: Practical examples of how the project can be applied in real-world scenarios.
-->

# Features

**Login Dialog**
- Account creation with email/password; app generates keys.
- Private keys accessible in settings.
- Pros: Simplified login; cons: potential need for a database.

**Messaging**
- Users can upload images/files, react to messages, and block contacts.
- Sent messages can be deleted.
- Group chats can be created, and users added/reacted to.

**Group Chat**
- Create, name, and set a picture for group chats.
- Manage users in group chats.

**Gallery**
- A 'gallery' tab shows all photos and videos from chats.

**Profile Customization**
- Users can set a name instead of sharing a public key.
- Profile pictures can be changed in profile settings.

**QR Code Key Sharing**
- Users can show a QR code of their public key for in-person sharing.
- Adding friends via QR code is possible through the contacts list.

**Contacts**
- Users can view a contacts list with profile summaries and chat links.
- Names and pictures can be assigned to contacts.
- Contacts can be removed or blocked.

**Search**
- Search for chats, friends, or texts within a chat.

<!--
**Statuses**
- Users can see the active status of contacts.
-->

___
# Setting Up a Proxy Server

Install nginx using `sudo apt install nginx`

## Use systemctl to run the bun react project
In order for a proxy server to effectively work, there must always be an instance of your Bun app running in the background. This can be done using .service files and systemctl on Ubuntu 22.

Firstly, create a bun react project

```
bun create react-app [name]
```

This should create a directory named whatever you put in `[name]`

Next, we need to create a bacj script file to run `bun start` in the proper directory so that our service can easity restart the app if needed. To do so:

```
nano run.sh
```

Paste the following code into th script file:

```bash
#! /bin/bash
source ${HOME}/.bashrc

cd /home/notis/Code/notis/code/frontend
export NODE_ENV=development
bun start
```

Next, create a .service file to always have the bun app running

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
ExecStart=[path/to/script]/run.sh

[Install]
WantedBy=multi-user.target
```

Note that you may have to change the `User` line to whatever user the Bun application is running on.

Also, `ExecStart` may need to be changed based on where your script is located. For this example, our `run.sh` script is located in `/home/notis/Code/notis/code/scripts/run.sh`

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
     Active: active (running) since Wed 2023-09-20 16:30:56 EDT; 11min ago
   Main PID: 33398 (run.sh)
      Tasks: 44 (limit: 19089)
     Memory: 341.5M
        CPU: 14.416s
     CGroup: /system.slice/notis.service
             ├─33398 /bin/bash /home/notis/Code/notis/code/scripts/run.sh
             ├─33399 "npm start" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" ""
             ├─33415 sh -c "react-scripts start"
             ├─33416 node /home/notis/Code/notis/code/frontend/node_modules/.bin/react-scripts start
             └─33427 /usr/local/bin/node /home/notis/Code/notis/code/frontend/node_modules/react-scripts/scripts/start.js
```

NOTE: If you notice the webserver seems outdated, like you are making changes and they are not showing up, run:

```
sudo systemctl restart notis
```

## Use systemctl to set up a nginx proxy server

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

## Visit the server on your browser
Fint the ip address of your machine and visit:
```
http://[your ip]
```

For example:
[`http://163.11.236.128`](http://163.11.236.128)

___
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

# Relay Testing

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
