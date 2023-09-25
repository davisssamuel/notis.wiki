[Home](https://github.com/davisssamuel/notis/wiki)

[Docs](https://github.com/davisssamuel/notis/wiki/Docs)
- Technical Notes
  - [Relay Implementation](https://github.com/davisssamuel/notis/wiki/Relay-Implementation)
- Research
  - Davis
    - [Private Messaging Service](https://github.com/davisssamuel/notis/wiki/Davis:-Private-Messaging-Service)
  - Katon
    - [Interesting Info](https://github.com/davisssamuel/notis/wiki/Katon:-Interesting-Info)
    - [Lightning Zaps Info](https://github.com/davisssamuel/notis/wiki/Katon:-Lightning-Info)
    - [Relay Resources](https://github.com/davisssamuel/notis/wiki/Katon:-Relay-Resources)
    - [General Information for All Project Ideas](https://github.com/davisssamuel/notis/wiki/Katon:-General-Information-for-All-Project-Ideas)
  - Lees
    - [BAND Clone](https://github.com/davisssamuel/notis/wiki/Lees:-BAND-Clone)
  - Lyall
    - [Bible Idea](https://github.com/davisssamuel/notis/wiki/Lyall:-Bible-Idea)
    - [YikYak Clone](https://github.com/davisssamuel/notis/wiki/Lyall:-YikYak-Clone)
    - [Relay Implementation](https://github.com/davisssamuel/notis/wiki/Relay-Implementation)
    - [Relay Setup](https://github.com/davisssamuel/notis/wiki/Lyall:-Relay-Setup)
    - [Rust](https://github.com/davisssamuel/notis/wiki/Lyall:-Rust)
    - [References](https://github.com/davisssamuel/notis/wiki/Lyall:-References)

[FAQs](https://github.com/davisssamuel/notis/wiki/FAQs)


***


# Getting Started
If you do not already have a Nostr Key Pair, there are many options available for creating a key pair in order to use Notis. Any of the following methods will work, but we do recommend using our app's built-in key pair generator.

## 1. Using Notis to Generate a New Key Pair

TODO: implement it and document it

General Idea:
- At login, the user has the option to paste a private key, or generate a new key pair
- If they press `Generate Key Pair`, then a popup will appear with their private key and LOTS OF WARNING REMINDERS telling them to save it or their account is lost
- Once they press `continue` they are automatically logged in to the app and can start using it, but are reminded to edit their profile and add a name a picture

## 2. Using nos2x to Generate a New Key Pair
NOTE: a Chromium-based web browser is required for this step

Install the [nos2x](https://chrome.google.com/webstore/detail/nos2x/kpgefcfmnafjgpblomihpgmejjdanjjp) extension

[nos2x](https://chrome.google.com/webstore/detail/nos2x/kpgefcfmnafjgpblomihpgmejjdanjjp) can be installed like any other Chrome extension. You will need to visit nos2x's options page in order to configure a key pair. This may vary based on browsers, but generally, right-click on the extension icon and click `options`. This will take you to this page: 

<img src="/images/options-page.png" alt="Options Page" width="500"/>

Assuming you do not already have key pair, press the `generate`. If you do already have a key pair, paste your private key into the field to the left of `generate`. Click `save` to save the key pair into the extension. Congratulations! You now have a Nostr "account."

NOTE: You do not have change anything in `preferred relays` unless you prefer to use a certain set of relays. We will not delve into this since it is not nescessary for getting started with Nostr.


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

## Relay Implementation

### Installation + Podman Setup
1. git clone -q https://git.sr.ht/\~gheartsfield/nostr-rs-relay (Cloned relay into our vm)
2. cd nostr-rs-relay
3. podman build -t nostr-rs-relay . (sets up a container using the DOCKERFILE)
4. mkdir data (create a data folder to store the .db file for the events received by the relay)
5. podman unshare chown 100:100 data (allows for the podman mount command to be used to store database information)
6. podman run -it --rm -p 7000:8080 \ (Runs the podman and changes the port from 8080 to 7000)
7.  --user=100:100 \ (userId mapping)
8.  -v $(pwd)/data:/usr/src/app/db:Z \ (Making database file)
9.  -v $(pwd)/config.toml:/usr/src/app/config.toml:ro,Z \ (Making config file)
10.  --name nostr-relay nostr-rs-relay:latest (Setting a relay name)

###  Podman Installation
1. sudo apt-get update
2. sudo apt-get -y install podman

### Podman Useful Commands
1. podman ps --all
2. podman start [container name]
3. podman stop [container name]
4. podman rm [container name]

### GO installation
1. sudo apt update -y
2. sudo apt install golang -y
3. go --version

### NOSCL Installation
**USED TO TEST THE RELAY**
1. go install github.com/fiatjaf/noscl@latest
## Noscl Usage
1. cd go/bin
2. ./noscl relay add ws://localhost:7000 (adds the local host relay)
3. ./noscl key-gen (used to generate a hex key to send messages)
4 ./noscl setprivate <hex private key>
5. ./noscl publish "hello world" (publishes messages to whatever relays have been added using the previous command)

### SqLite Installation
1. sudo apt update
2. sudo apt install sqlite3
3. sqlite3 --version

### SqLite Useful Commands
**These commands apply to the data.db file that logs events on the relay which is located at nostr-rs-relay/data**
1. sqlite3 nostr.db
2. .help
3. .tables (check tables of a certain database)
4. .databases (check the number of databases)
5. sqlite3 nostr.db 'SELECT * FROM event' (shows all the information located in the event table for the nostr.database)