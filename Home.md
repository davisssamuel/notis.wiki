[Home](https://github.com/davisssamuel/notis/wiki)

[Docs](https://github.com/davisssamuel/notis/wiki/Docs)
- Getting Started
  - [Creating a Key Pair](https://github.com/davisssamuel/notis/wiki/Creating-a-Key-Pair)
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

If you do not already have a Nostr Key Pair, there are many options available to you for creating a key pair to use in Notis. Any of the following methods will work, but we do recommend using our app's build-in key pair generator.
## 1. Use Notis to Generate a New Key Pair

TODO: implement it and document it

General Idea:
- At login, the user has the option to paste a private key, or generate a new key pair
- If they press `Generate Key Pair`, then a popup will appear with their private key and LOTS OF WARNING REMINDERS telling them to save it or their account is lost
- Once they press `continue` they are automatically logged in to the app and can start using it, but are reminded to edit their profile and add a name a picture

## 2. Use nos2x to Generate a New Key Pair
NOTE: a Chromium-based web browser is required for this step

Install the [nos2x](https://chrome.google.com/webstore/detail/nos2x/kpgefcfmnafjgpblomihpgmejjdanjjp) extension

[nos2x](https://chrome.google.com/webstore/detail/nos2x/kpgefcfmnafjgpblomihpgmejjdanjjp) can be installed like any other Chrome extension. You will need to visit nos2x's options page in order to configure a key pair. This may vary based on browsers, but generally, right-click on the extension icon and click `options`. This will take you to this page: 

<img src="https://raw.githubusercontent.com/davisssamuel/notis/main/images/options-page.png" alt="Options Page" width="100%"/>

Assuming you do not already have key pair, press the `generate`. If you do already have a key pair, paste your private key into the field to the left of `generate`. Click `save` to save the key pair into the extension. Congratulations! You now have a Nostr "account."

NOTE: You do not have to change anything in `preferred relays` unless you prefer to use a certain set of relays. We will not delve into this since it is not necessary to get started with Notis.