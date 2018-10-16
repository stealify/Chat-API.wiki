# **Welcome to the Chat API wiki!**
![wiki](https://i.imgur.com/CXeNTLz.png)
--
Do you have a question? See if it's answered in the [FAQ](https://github.com/mgp25/Chat-API/wiki/Frequently-asked-questions)!

## Quick Navigation

| **WhatsApp Legal** | **Setup Guide** | **Technical Documentation** | **Commit history and WhatsApp updates** |
| ------------- | ------------- | ------------- | ------------- |
| ![legal](https://github.com/snowplow/snowplow/wiki/images/help.png)| ![setup](https://github.com/snowplow/snowplow/wiki/images/tools.png) | ![technical](https://github.com/snowplow/snowplow/wiki/images/database.png) | ![commit](https://github.com/snowplow/snowplow/wiki/images/users.png)
|  [WhatsApp EULA](http://www.whatsapp.com/legal/?l=en)  | [Dependencies](https://github.com/mgp25/Chat-API/wiki/Dependencies) | [Technical info.](#technical-information) |[Updates log](https://github.com/mgp25/Chat-API/wiki/WhatsApp-incoming-updates) |
| WhatsApp Legal also known as EULA. Contains all terms and conditions. | All the things you need to make Chat API works | Detailed technical documentation about how WhatsApp works. | Detailed information about code modifications and WhatsApp updates


* **[Chat API Documentation](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation)**
  * **[Getting started](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#getting-started)**
    * [Constructor](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#constructor)
    * [Number registration](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#number-registration)
    * [Connect and login to WhatsApp](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#connect-and-login-to-whatsapp)
    * [Using events](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#using-events)
    * [Sending messages](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#sending-messages)
    * [Receiving messages](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#receiving-messages)
    * [Requesting 'Last seen' and profile picture](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#requesting-last-seen-and-profile-picture)
    * [Presence subscription/unsubscription](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#presence-subscriptionunsubscription)
    * [Creating a group](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#creating-a-group)
    * [Leaving/Deleting a group](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#leavingdeleting-a-group)
    * [Managing a group](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#managing-a-group)
    * [Migrate your number to a new one](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#migrate-your-number-to-a-new-one)
    * [Keep alive](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#keep-alive)
    * [Sending vCards](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#sending-vcards)
    * [Saving messages in a db](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#saving-messages-in-db)
    * [Dependencies](https://github.com/mgp25/Chat-API/wiki/Dependencies)
    * [Nodes](https://github.com/mgp25/Chat-API/wiki/nodes)
  * **Events and Functions**
    * [List of all events](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#list-of-all-events)
    * [List of all functions](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#list-of-all-functions)
  
## Technical Information
* [WhatsApp Registration Flow](https://github.com/mgp25/Chat-API/wiki/WhatsApp-Registration-Flow)
* [WhatsApp Workflow](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#whatsapp-workflow)
   - [First login](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#fist-login)
   - [Other login](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#other-logins)
   - [Sending a message](https://github.com/mgp25/Chat-API/wiki/WhatsAPI-Documentation#sending-a-message-contact-must-be-synced)
* [Sync procedure](https://github.com/mgp25/Chat-API/wiki/Sync)
* [FunXMPP Protocol](https://github.com/mgp25/Chat-API/wiki/FunXMPP-Protocol)
* [Authentication Overview (WA 2.0)](https://github.com/mgp25/Chat-API/wiki/Authentication-Overview-%28WA-2.0%29)
* [Token Generation](https://github.com/mgp25/Chat-API/wiki/Token-Generation)
* [Extracting PW from device](https://github.com/mgp25/Chat-API/wiki/Extracting-password-from-device)
* [End to end encryption](https://github.com/WHAnonymous/Chat-API/wiki/End-to-end-encryption)