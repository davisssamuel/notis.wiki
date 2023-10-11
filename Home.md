<!--
This section serves as an entry point for new users. It should provide a quick overview of the app's goals, instructions on how to install and set up the app, and a quick start guide to help users get up and running.
-->

Welcome to the Notis Docs, your go-to resource for comprehensive documentation on the application. Whether you're a new user or a seasoned expert, you'll find valuable information and guides here to help you make the most of the application. Let the side panel navigation be your guide when looking for specific documentation.

# About

Notis is a cutting-edge private messenger that harnesses the power of the [Nostr protocol](https://nostr.com) to provide you with secure and efficient communication. Whether you're chatting with friends, colleagues, or family, Notis ensures your conversations stay private and protected.

## Features

👥 **Contacts**

💬 **Group Chats**

📲 **Profile Sharing**

📂 **Multimedia Sharing**

💸 **Secure Payments**
___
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