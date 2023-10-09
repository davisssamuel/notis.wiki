This section is dedicated to explaining how to use the app. It can include information on basic usage, advanced features, examples, and common use cases. Essentially, it guides users on how to make the most out of the app's functionalities.

<!--
- Basic Usage: Simple examples and explanations of the fundamental features.
- Advanced Features: In-depth information on advanced functionalities and capabilities.
- Examples and Code Snippets: Code samples to illustrate usage scenarios and best practices.
- Common Use Cases: Practical examples of how the project can be applied in real-world scenarios.
-->


# Features

## Profile Customization:

* User decides they are tired of having to share their public key with everyone, and wants to share a name instead. They can go to profile settings and set one.
* User decides they want people who look them up to see a profile picture. They can go to profile settings and change their profile picture

## QR Code Key Sharing:

* User decides they want to share their profile in-person rather than telling their friends to "look them up". User can go to their contacts list and click "Show QR Code". This will show a QR code generated from their public key so that friends can easily scan it and add them
* User wants to add a friend VIA a QR code. User can go to their contacts list and click "add from QR Code", which will prompt them to find the QR code wither "from Camera" or "from an image". Once a scan is made, the user is added to their contacts.

## Contacts List

* User decides that instead of just looking through their chats to determine who people are, they want a contacts list. User can visit their contacts list to see a full list of their added contacts Pressing on a contact brings up a summary of the friend's profile along with links to all of the chats the User and the friend are in together (individual and/or group chats)
* User can assign a name to a contact if their friend has not yet added a name to their profile
* User can assign a name to a contact even if their friend already has a name assigned to their profile
* User can assign a picture to a contact if their friend does not already have one
* User can assign a picture to a contact even if their friend already has one assigned to their profile
* Users can remove contacts
* Users can block contacts

## Messaging:

* Users can upload images/share files - open camera app in the messages (NIP-94?)
* Users can react to messages received
* Users can block contacts if they do not wish to receive any more messages from a user
* Users can delete sent messages (NIP-09)
* Users can add other users to a group chat
* Users can react to messages (NIP-25)

## Group Chat
* Create a group chat with different users in your contact list
* Set a name for the group chat
* Set a contact picture for the group chat
* Remove and add users from the group chat

## Light/Dark mode

## Gallery
* User wants to see all pictures and videos sent in a chat all in one place. They can visit a `gallery` tab to view all photos and videos sent in one place, kind of like a standard photo gallery app

## Statuses
* Users can see when a contact is currently active
* NIP-38?

## Search

* Users can search for particular chats in their list of chats
* Users can search for particular friends in their list of contacts
* Users can search within a particular chat for certain texts sent

## Login Dialog

* users can create an account with an email and password
* the app generates the public and private keys for them
* private keys can still be accessed within the app settings
* pros: abstracts login, easier for the tech illiterate
* cons: may need database to store email/password pairs and their corresponding keys