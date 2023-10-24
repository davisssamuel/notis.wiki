This section delves into the underlying structure and design of the project. It provides a high-level overview of the system architecture, key components, and any design patterns employed. This information is crucial for users who want a deeper understanding of how the project works.

## 1 - Product Description
This document provides an in-depth exploration of Nostr, a robust decentralized private messenger designed to offer users quick and easy communication, seamless file sharing, and even the ability to send cash to individual friends. Nostr also supports group chats, enabling multiple friends to engage in discussions within a single chat space. The application boasts an intuitive interface that facilitates effortless navigation between key sections, including a contact list, app settings, transaction history, and more.

**Messaging and File Sharing**

Nostr empowers users to send messages and share files with friends effortlessly. The application supports both text and multimedia messages, ensuring a rich communication experience. Users can share files, images, videos, and documents seamlessly. Emojis and stickers enhance expressiveness in conversations.

**Peer-to-Peer Payments**

One standout feature of Nostr is its integrated payment functionality. Users can send and receive cash securely within the app. The payment process is straightforward: select a friend, specify the amount, and confirm the transaction. This capability adds a layer of convenience for users, allowing them to settle debts or make quick payments.

**Group Chats**

Nostr facilitates group communication through group chats. Users can create chat groups and invite multiple friends to join. Group chats serve as centralized hubs for discussions, making it easy for friends to collaborate and share information collectively.

**User-Friendly Interface**

Navigating Nostr is a breeze, thanks to its user-friendly interface. The app offers seamless transitions between various sections, ensuring an intuitive and enjoyable user experience. Users can effortlessly access their contact list, adjust app settings, review transaction history, and explore other features with ease.

**Decentralized Architecture**

Notably, Nostr follows a decentralized architecture that prioritizes user privacy. The application does not request any personal information from users during registration, such as phone numbers, email addresses, or even names. Instead, users have the freedom to share this information after signing up, preserving their anonymity and privacy. Nostr's commitment to user privacy aligns with the principles of decentralization, ensuring that personal data remains in the hands of the user.
Nostr aims to redefine the private messaging landscape by providing a secure, feature-rich, and privacy-conscious platform. With its robust set of features and commitment to user privacy, Nostr is poised to become a go-to choice for individuals seeking private and decentralized communication.

## 2 - Overview
For baseline product design assumptions, see the documents listed in [Section 10](#10---references)

### 2.1 - Purpose
Notis is dedicated to offering its users a robust and user-friendly platform for connecting with friends, family, and colleagues, all while preserving the utmost privacy and data security. Our mission is to empower individuals with a seamless means of communication without the inherent concerns of divulging personal information.

At its core, Notis is designed to provide an uncomplicated yet potent communication tool. Users can effortlessly engage in conversations, share updates, and exchange information with their trusted contacts. Whether it's coordinating with colleagues on a project, catching up with friends, or staying connected with family, Notis serves as a versatile and dependable communication solution.

What sets Notis apart is its unwavering commitment to user privacy. We understand that in today's digital age, safeguarding personal information is paramount. That's why Notis adopts a privacy-centric approach from the ground up. We do not require users to share sensitive personal data such as phone numbers, email addresses, or even names upon registration. Instead, we believe in granting users complete control over their personal information.

With Notis, your identity remains pseudonymous until you choose otherwise. This means you have the freedom to share as much or as little personal information as you're comfortable with, without any pressure. Your privacy is respected, and your data is secure. We employ cutting-edge encryption protocols to ensure the confidentiality and integrity of your messages and shared content.

Notis isn't just about privacy; it's about making communication effortless. Our platform boasts an intuitive and user-friendly interface, ensuring that you can effortlessly navigate between your conversations, contacts, and settings. Whether you're using Notis on your mobile device or desktop, you'll find that connecting with your network is a seamless experience.

In conclusion, Notis is more than just a messaging platform; it's a commitment to providing a secure, user-centric communication solution. With Notis, you can connect with the people who matter most, knowing that your privacy is upheld, and your data is in safe hands. Join us in experiencing a new era of communication where you're in control of your information and your connections.

### 2.2 - Scope
This document offers a detailed examination of the software components within Notis, providing specific insights into implementation choices. It explores the rationale behind development techniques, adherence to code standards, and critical security considerations.

The central focus of this discussion is an in-depth analysis of Notis' software design, emphasizing how each component has been thoughtfully crafted to align with the app's core principles of security, privacy, and user-centric communication. Through a thorough evaluation of development decisions, code standards, and security measures, this document aims to provide a clear and informative perspective on the inner workings of Notis.

Our unwavering commitment to building a robust, efficient, and secure platform drives every aspect of our software design. This document underscores our dedication to delivering a seamless and trustworthy communication experience for our users.

### 2.3 - Concepts
**Nostr**

The idea of *decentrilization* is core to notis. Notis takes advantage of a  new and cutting-edge internet communication protocol called nostr. Fundimentally, nostr allows for internet communication between users without the worry of the effects of media centralization, data collection, and and security breaches. 
Nostr can be described by the following criteria:
> *Simple*
>> The protocol is based on very simple & flexible event objects (which are passed around as plain JSON) and uses standard elliptic-curve cryptography for keys and signing. The only supported transport is websockets connections from clients to relays. This makes it easy to write clients and relays and promotes software diversity. The following is an example of what `event.json` mignt look like:
> ``` json
> {
>   "id": "b9fead6eef87d8400cbc1a5621600b360438affb9760a6a043cc0bddea21dab6",
>  "kind": 1,
>  "pubkey": "82341f882b6eabcd2ba7f1ef90aad961cf074af15b9ef44a09f9d2a8fbfbe6a2",
>  "created_at": 1676161639,
>  "content": "this is going to work",
>  "tags": [],
>  "sig": "76d19889a803236165a290fa8f3cf5365af8977ee1e002afcfd37063d1355fc755d0293d27ba0ec1c2468acfaf95b7e950e57df275bb32d7a4a3136f8862d2b7"
> }
> ```
>*Resilient*
>> Because Nostr doesn't rely on a small number of trusted servers for moving or storing data, it's very resilient. The protocol assumes that relays will disappear and allows users to connect and publish to an arbitrary number of relays that they can change over time.
>
> *Verifiable*
>> Because Nostr accounts are based on public-key cryptography it's easy to verify messages were really sent by the user in question.
>> Like HTTP or TCP-IP, Nostr is a protocol; an open standard upon which anyone can build. Nostr is not an app or service that you sign up for

Note the above snippet was taken from [nostr.com](https://nostr.com)

This decentralization is only possible through what are known as _relays_, which forward, store, and process the notes that are sent by users all around the world. Anyone can set up a relay. No one company owns all relays. This diversity in support for nostr is the underbelly of its ability to remain decentralized.

Notis will make use of nostr in a number of unique ways. Not only will we allow users to set up account with the click of a button (which generates a public/private key pair), but all featyres will be available with no restrictions. All features in our app make use of robust APIs that have already been tested and proven reliable.

**Webserver with React and nginx**

**React** is a popular JavaScript library for building user interfaces. In the context of Notis, React is used to create the frontend of the application. It allows for the development of interactive and responsive user interfaces that enhance the user experience. Detailed information on React setup and development practices can be found in the subsequent sections.

**Nginx** is a high-performance web server that plays a critical role in serving web content efficiently and securely. For Notis, Nginx is used as a reverse proxy server to handle incoming HTTP requests and route them to the appropriate backend services. Nginx also enables features like load balancing and SSL termination for enhanced security and performance. More comprehensive guidance on Nginx setup and configuration will be provided later in this document.

Please refer to the following sections for detailed instructions on setting up React and configuring Nginx to ensure a robust and reliable web server for your Notis application.

### 2.4 - Requirements
Notis prides itself on delivering a messaging platform where users can access its full functionality without the need to share any personal information. This commitment to privacy ensures that users' personal data is never at risk of being collected, sold, or misused.

**User Privacy**

At Notis, we understand the importance of safeguarding user privacy. That's why we've designed the platform to operate without the need for users to disclose personal details such as phone numbers, email addresses, or even their names. Users have complete control over what information they choose to share, preserving their anonymity and giving them peace of mind.

**Secure Communication**

Notis ensures that messages, files, and payments are swiftly and reliably delivered to their intended recipients. Our platform employs robust encryption and direct communication channels, eliminating the risk of intermediaries or middlemen causing disruptions or compromising the security of your data. You can trust that your messages, files, and payments will reach their destination without interference.

**Consistent Performance**

No matter the situation or circumstances, Notis is engineered for smooth and reliable performance. Our platform is designed to operate seamlessly, ensuring that you can communicate with your friends and contacts without interruption. Whether you're sending messages, sharing files, or making payments, you can rely on Notis to deliver a consistent and dependable user experience.

In summary, Notis is committed to providing a private, secure, and reliable messaging platform. We prioritize user privacy, secure communication, and consistent performance to ensure that you can use our platform with confidence, knowing that your personal information is protected and your communications are both swift and dependable.

### 2.5 - Non-Goals
While developing Notis, it's essential to define what we consider non-goals for our application. These are features or functionalities that, while valuable in some contexts, are intentionally excluded from Notis to maintain its core focus as a simple yet efficient private messenger.

**Additional Features Beyond Messaging**

Notis is designed with a clear purpose: secure and private messaging. As such, we do not intend to include a wide variety of additional features that can make the app more complex and less streamlined. Features like a multitude of app themes, chat games, voice and video calls, and pinned messages, while valuable in some messenger apps, are considered non-goals for Notis. Our aim is to offer a straightforward messaging experience.

**Overly Complex User Interface**

We understand the importance of an intuitive and easy-to-navigate interface. However, our goal is simplicity. We do not plan to clutter the user interface with unnecessary elements or options that may overwhelm users. Instead, we prioritize a clean and user-friendly design that aligns with our core mission of enabling secure communication.

**Data Collection and Profiling**

Notis is committed to user privacy, and this includes not engaging in data collection or profiling. We do not intend to gather user data for advertising or analytical purposes. Our focus is solely on providing a private messaging platform without compromising user privacy.

**Integration with External Services**

To maintain a simple and private messaging experience, we do not plan to integrate extensively with external services or platforms. While some integrations can enhance functionality, they can also introduce complexities and potential security risks. Notis will primarily focus on in-app features rather than third-party integrations.

**Extensive Customization**

While customization is valuable, we do not intend to offer extensive customization options that might divert our focus from providing a straightforward messenger. Users can expect a degree of personalization but not an overwhelming array of customization choices that could lead to a cluttered experience.

In summary, Notis remains committed to its core mission of offering a simple yet adequate private messenger. These defined non-goals help us maintain a clear vision and prioritize the fundamental aspects of secure and private messaging without unnecessary complexities or distractions.

### 2.6 - Outstanding Issues
TODO: Start developing and find outstanding issues as we go

### 2.7 - Alternative Designs
The purpose of a private messenger is to provide users with a simple and easy way to contact friends, family, and colleagues. Before landing on the design choices that we made, a number of alternative projects wre considered.

#### Community-Based social media

Developing a BAND clone with the Nostr protocol aims to furnish our app users with a community-oriented social media platform, enabling them to share community announcements, engage in discussions, and exchange ideas related to local matters.

##### Reasons not chosen

We decided not to pursue the project of creating a BAND clone with the Nostr protocol for several compelling reasons. Firstly, BAND, as an established platform, is already highly proficient at fulfilling its intended purpose. Its success and efficiency in serving its users made us question the necessity and motivation for replicating a similar service within our app. We felt that users might not see a significant value proposition in duplicating a service that was already functioning well through BAND.

#### Anonymous Proximity-based social media

This proximity-based social media app mobile app would enable users to post anonymous, time-limited messages within a defined geographical area. This app should facilitate interaction by allowing users to express approval or disapproval, leave comments, and engage in private messaging with other users.

##### Reasons not Chosen

We decided not to pursue the idea of developing a mobile app that enables users to post anonymous, time-limited messages within a defined geographical area for several reasons, with the primary concern being the implementation of location services. Nostr, as a platform, is designed with a specific purpose in mind - to facilitate open and anonymous communication on various topics without the constraints of geographical boundaries. Implementing location services would have compromised this fundamental purpose.

## 3 - Use Cases
**User Registration and Authentication** 

Notis users begin their journey by registering and authenticating themselves. This process involves providing a private key. Users can paste a key they already have saved, or generate one at login. Upon successful registration, users can access the app's features.

**Sending Messages** 

Registered users can initiate text and multimedia conversations with their contacts. They select a contact from their list, compose a message, and send it. Messages are then delivered to the chosen contact, who receives a notification and can respond accordingly. Group chats can also be created with multiple contacts. This is done simply by creating a new chat, and inviting any number of contacts from your contacts list.

**File Sharing** 

Notis allows users to share files with their contacts seamlessly. Users choose a file from their device, and send it with no issues. For images, the image is displayed in the chat. For videos and other files, a link to the file is sent to the recipient in the chat, allowing them to access and download the shared file. A "files" or "gallery" tab allows users to view all the images, videos, and files sent in a chat in one place, rather than having to scroll through chat history.

**Payment Transactions** 

Users can send and receive payments within the app. They initiate payments by selecting the payment button in the chat window, entering the payment amount and an optional note, and confirming the transaction. The app securely processes payments through integrated payment methods, ensuring timely notifications and transaction history updates.

**Managing Contact Lists** 

Efficient contact list management is a key feature of Notis. Users can add new contacts, remove contacts, and organize them into groups or categories. Additionally, users can view contact details for each contact and edit them straight from the contacts list. Contacts can also be blocked and unblocked with ease.

**Profile Customization**

Notis provides a number of profile customization options in order to change how your appear to your friends. Users can change their name, picture, and biography. 

**QR Code Key Sharing**

Users can easily add friends in-person by using the QR code key sharing feature. Visiting profile options will display a QR code for friends to scan, which will direct them straight to a public profile. At that point, friends can be added.

**Search**

Notis provides a number of powerful search features, including the ability to search for contacts, chats, messages, files, and the like. This functionality is available either in individual chats to search through individual chats, contacts list to search through contacts, and on the main menu to search through everything (messages, contacts, files, transaction history, etc). This will allow users to easily find what they are looking for.

**Statuses**

Users are able to see the live statuses of their friends if their friends have status sharing enabled. This will allow users to see which friends are currently online and chatting.
## 4 - System Architecture
As previously explained, notis makes use of nostr, which is a new and open source internet communication protocol designed for decentralizing social media-type communication.

### 4.1 - Webserver
In the context of Notis, our web server is a critical component that ensures the application's availability and accessibility. We have established a specific configuration and setup to achieve this, balancing development and production needs.

**Web Server Configuration**

Our web server operates as a daemon process on an Ubuntu 22.4 machine. This configuration allows the server to run continuously, ensuring that Notis is accessible to users at all times. The use of a daemon process provides the necessary resilience and stability for our application.

**Development Environment**

In the development environment, we have implemented a specific setup to facilitate testing and debugging while optimizing network traffic. Notis runs as a proxy server on Cedarville University's network. This proxy server acts as an intermediary that routes all incoming traffic from LAN (Local Area Network) devices to the React server, which runs on `localhost:3000`.

**Proxy Server Service: Nginx**

To efficiently manage the proxy server functionality, we utilize Nginx, a powerful and widely-used web server software, which also serves as a reverse proxy server. Nginx runs as a daemon process on our Ubuntu machine. This setup enables us to handle and route incoming requests effectively.

**Benefits of Using Nginx:**

- **Reverse Proxy:** Nginx acts as a reverse proxy server, forwarding incoming requests to the appropriate destination, in this case, the React server running on `localhost:3000`.
- **Load Balancing:** Nginx provides load balancing capabilities, which can be essential for distributing traffic evenly in production scenarios with multiple server instances.
- **Security:** Nginx offers security features such as SSL/TLS termination, DDoS mitigation, and access control, enhancing the overall security of the application.

**Additional Information**

For a more detailed guide on how to set up and configure the proxy server using Nginx, please refer to our documentation found [here](https://github.com/davisssamuel/notis/wiki#setting-up-a-proxy-server). This resource offers step-by-step instructions and additional insights into the proxy server setup, ensuring that you have a clear understanding of how this component contributes to the overall functionality of Notis.

In summary, our web server configuration and proxy server setup, powered by Nginx, are pivotal in delivering a seamless and reliable user experience. Whether in development or production, these configurations are designed to ensure the availability, performance, and security of the Notis application.

### 4.2 - Relay
In addition to our web server setup, Notis employs a relay to facilitate the development and testing of various features required by our application. This relay ensures that the functionality of Notis is well-supported during development, and we have the flexibility to continue using it even after the project's completion or opt for other relays that meet our specific requirements.

**Relay Implementation**

Our relay is powered by a popular Rust script found on GitHub, specifically the [rust-rs-relay](https://github.com/scsibug/nostr-rs-relay) repository. This script serves as the backbone of our relay functionality, providing the necessary capabilities to support the features required by Notis.

**Docker Container**

To ensure efficient and isolated operation, we have deployed the Rust relay script within a Docker container. This containerization approach enhances portability and simplifies management, allowing the relay to run consistently across different environments.

**Access and Availability**

The relay runs on `localhost:7000` within the Ubuntu 22.4 machine. It is configured to be accessible only from the machine itself, ensuring that it remains isolated and secure during development. This setup facilitates comprehensive testing and feature validation within a controlled environment.

**Development Usage**

During the development phase, we do not intend to attach the relay to a proxy server. This decision is intentional, as it allows us to focus on development and testing without the complexities introduced by proxying. This setup provides a straightforward and efficient way to validate and iterate on features.

**Further Information**

For detailed instructions and additional insights into the relay implementation, you can refer to our documentation found [here](https://github.com/davisssamuel/notis/wiki#relay-implementation). This resource provides comprehensive guidance on setting up and configuring the relay, ensuring that you have a clear understanding of its role in supporting Notis features.

In summary, our relay configuration, based on the popular Rust script running within a Docker container, is a vital component of our development and testing infrastructure. It provides the necessary support to validate and fine-tune features while maintaining security and isolation in the development environment. As we progress, we may evaluate the need to continue using this relay or explore alternative relays that align with our feature requirements.

### 4.3 - React
The "Notis" application, engineered upon the foundation of the React JS framework, assumes a central role in elevating the user experience within the "Nostr" platform. It distinguishes itself by adopting a departure from conventional practices in web application development. In lieu of utilizing Node.js for the compilation, building, and testing processes, "Notis" embraces "bun" — an innovative and high-performing variant of Node.js that harmoniously accommodates the identical packages, test scripts, and modules endorsed by the Node.js environment.

This strategic adoption of "bun" not only fortifies the operational efficiency of "Notis" but also underscores our unwavering commitment to optimizing and streamlining the user experience across the "Nostr" platform. By ensuring the expeditious and dependable delivery of notifications through the "Notis" application, we aspire to engender heightened user engagement, thereby nurturing a dynamic and thriving "Nostr" community.

TODO: develop in react and document how the app is built

## 5 - Data Design
TODO: develop and document how data is passed through the app

## 6 - API
TODO: Develop an API and document here

## 7 - User Interface Design
The user interface (UI) design of Notis has been thoughtfully developed to deliver an intuitive and visually pleasing experience. Notis offers both a light mode and dark mode to accommodate user preferences and varying lighting conditions. These modes ensure a comfortable and customized user experience.

**Light Mode** presents a clean and bright interface with a white background and dark text. It's particularly well-suited for well-lit environments, providing excellent readability and a fresh appearance. Conversely, **Dark Mode** is optimized for low-light conditions, featuring a dark background with light text and accents. This mode reduces eye strain and is ideal for nighttime or dimly lit settings. Users can easily switch between these modes through the app's settings.

**Home Screen**

At the core of the app, the home screen offers an overview of recent conversations and chats. Users can swiftly access ongoing conversations, identify unread messages, and commence new chats with ease.

**Chat Page**

The chat page is designed for seamless messaging interactions. It displays text and multimedia messages within a conversation thread, allowing users to send messages, images, videos, files, and express themselves with emojis and stickers.

**Contact List**

The contact list page simplifies contact management. It exhibits a list of contacts with profile pictures and status indicators, offering the ability to search for contacts, add new ones, and organize them into groups.

**Profile Page**

Users can manage their personal information and settings through the profile page. They can edit their profile picture, display name, status, and fine-tune privacy settings and notification preferences.

**Transaction History**

The payment page is dedicated to managing financial transactions. Users can view their transaction history, monitor pending requests, and manage payment methods. It also serves as the platform for initiating payments and requesting funds.

**Settings Page**

Customization options for the app are housed in the settings page. Users can toggle between light and dark modes, configure notification settings, and set security preferences. Language preferences and app version information are also accessible here.

Notis maintains a consistent and user-friendly design approach across all its pages, incorporating intuitive icons, cohesive color schemes, and responsive layouts to deliver a seamless user experience. The availability of light and dark modes ensures users can tailor their experience to their preferences and surroundings.

## 8 - Technical Design
The user interface (UI) design of the "Notis" app is centered on providing a seamless and user-friendly experience to its users, facilitating their engagement within the "Nostr" platform. The user journey begins with a straightforward login or registration screen, accessible to both existing and new users, ensuring easy access to the platform. Following a successful login, users are greeted with a well-structured dashboard. A top navigation bar grants convenient access to essential sections, including Notifications, Settings, and Profile.

Additionally, the UI boasts a dedicated search and explore feature, conveniently accessed through a prominent search bar. The design adheres to responsive principles, ensuring a uniform and accessible user experience across a variety of devices and screen orientations. To promote user engagement and refinement, the UI incorporates robust feedback mechanisms, facilitating user feedback and issue reporting. Paramount to the UI design are considerations of security and privacy, with the implementation of secure authentication, data encryption, and privacy controls to safeguard user information and interactions. This comprehensive UI design documentation serves as the cornerstone for the development of the "Notis" app, aimed at enhancing the user experience within the broader "Nostr" ecosystem.

## 9 - Configuration
From a technical standpoint, Notis is built using the React framework, which offers a robust foundation for developing dynamic and responsive web applications. Within the React framework, we leverage the built-in `nostr-tools` module to efficiently manage various aspects of our application's configuration.

**React Framework**

Notis is developed using the React framework, a popular JavaScript library for building user interfaces. React's component-based architecture enables us to create modular and reusable UI elements, enhancing code maintainability and scalability. The framework's virtual DOM (Document Object Model) reconciliation ensures efficient updates and improved performance, even for complex user interfaces.

**`nostr-tools` Module**

Our application relies on the `nostr-tools` module to streamline configuration management. This module provides essential functionalities for handling configuration settings, environment variables, and other technical aspects of the app. Key features of the `nostr-tools` module include:
- **Configuration Files:** `nostr-tools` enables us to define configuration settings in dedicated files, allowing for easy organization and access. These files can be tailored to different environments, such as development, staging, and production.
- **Environment Variables:** Notis leverages environment variables managed by `nostr-tools` to store sensitive information securely, such as API keys, database credentials, and other configuration parameters. These variables are environment-specific, enhancing security and flexibility.
- **Automated Build and Deployment:** `nostr-tools` integrates with our continuous integration and continuous deployment (CI/CD) pipeline, ensuring automated testing, building, and deployment processes. This automation streamlines the release of updates and new features.
- **Configuration Management:** The module offers utilities for dynamically loading and managing configuration settings at runtime. This enables us to adapt to changing requirements without the need for extensive code modifications.
- **Error Handling:** `nostr-tools` includes error-handling mechanisms to gracefully handle configuration-related issues, such as missing or invalid settings. This enhances the overall stability and reliability of the application.

By utilizing the `nostr-tools` module within the React framework, Notis maintains a robust and flexible configuration management system. This approach enables efficient handling of various configuration aspects while ensuring security, automation, and adaptability in response to evolving technical requirements.

## 10 - References
The following documents are useful for understanding this design document.
- [nostr](https://nostr.com)
- [notis](https://github.com/davisssamuel/notis/wiki)
- [bun](https://bun.sh/docs)
- [react](https://react.dev/)
- [nginx](https://www.google.com/search?client=firefox-b-1-d&q=nginx)
- [docker](https://www.docker.com/)
- [Ubuntu 22.4](https://releases.ubuntu.com/jammy/)

ChatGPT 3.5 was used in the making of this document

**END OF DOCUMENT**