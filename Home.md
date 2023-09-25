[Home](https://github.com/davisssamuel/notis/wiki)

[Docs](https://github.com/davisssamuel/notis/wiki/Docs)
- Technical Notes
  - [Decoding Keys](https://github.com/davisssamuel/notis/wiki/Decoding-Keys)
  - [Setting Up a Proxy Server](https://github.com/davisssamuel/notis/wiki/Setting-Up-a-Proxy-Server)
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
If you do not already have a Nostr Key Pair, there are many options available to you for creating a key pair to use in Notis. Any of the following methods will work, but we do recommend using our app's build-in key pair generator.
## 1. Use Notis to Generate a New Key Pair

TODO: implement it and document it

General Idea:
- At login, the user has the option to paste a private key, or generate a new key pair
- If they press `Generate Key Pair`, then a popup will appear with their private key and LOTS OF WARNING REMINDERS telling them to save it or their account is lost
- Once they press `continue` they are automatically logged in to the app and can start using it, but are reminded to edit their profile and add a name a picture

## 2. Use nos2x to Generate a New Key Pair
# Notis
Cedarville University's Senior Design Project based on the [Nostr](https://nostr.com) protocol

## Getting Started with Nostr
The following is a comprehensive tutorial for setting up an account (public/private key pair) in order to use various Nostr clients.

### Choosing a Client
There are several different Nostr clients that make use of Nostr's many features and capabilities. Many are available as a web application and for both iOS and Android devices. A comprehensive list can be found [here](https://www.nostrapps.com). Some clients allow you to set up a key pair in-app. There is nothing wrong with doing it this way, but we do reccomend using a web-browser as outlined in [the following](#creating-a-key-pair) step for consistency's sake.

### Creating a Key Pair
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


