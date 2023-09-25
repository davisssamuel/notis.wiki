# Relay Setup
## Installation + Podman Setup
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
##  Podman Installation
1. sudo apt-get update
2. sudo apt-get -y install podman
## Podman Useful Commands
1. podman ps --all
2. podman start [container name]
3. podman stop [container name]
4. podman rm [container name]
## GO installation
1. sudo apt update -y
2. sudo apt install golang -y
3. go --version
## NOSCL Installation
**USED TO TEST THE RELAY**
1. go install github.com/fiatjaf/noscl@latest
## Noscl Usage
1. cd go/bin
2. ./noscl relay add ws://localhost:7000 (adds the local host relay)
3. ./noscl key-gen (used to generate a hex key to send messages)
4 ./noscl setprivate <hex private key>
5. ./noscl publish "hello world" (publishes messages to whatever relays have been added using the previous command)
## SqLite Installation
1. sudo apt update
2. sudo apt install sqlite3
3. sqlite3 --version
## SqLite Useful Commands
**These commands apply to the data.db file that logs events on the relay which is located at nostr-rs-relay/data**
1. sqlite3 nostr.db
2. .help
3. .tables (check tables of a certain database)
4. .databases (check the number of databases)
5. sqlite3 nostr.db 'SELECT * FROM event' (shows all the information located in the event table for the nostr.database)
