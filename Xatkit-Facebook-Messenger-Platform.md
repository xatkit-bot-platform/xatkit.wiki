This page will show you how to build and install the [Facebook Messenger Xatkit platform](https://github.com/xatkit-bot-platform/xatkit-facebook-messenger-platform) and also how to locally 
start an example bot on your own Facebook page. [Here is also a video](https://youtu.be/Gh1LWseDMfc) that will go through both the prerequisite installations and this guide.

Refer to the [FB Messenger platform](https://github.com/xatkit-bot-platform/xatkit-facebook-messenger-platform) 
itself for the detailed list of events, actions and options available in this platform to help you build Messenger 
chatbots.

**NB! This guide may be outdated after the 16th of December, because of updates to the Facebook Messenger API which are not under our control.**

# Prerequisites

In order to set up your own Facebook Messenger bot, you first must have installed and built [Xatkit](https://github.com/xatkit-bot-platform/xatkit/wiki/Build-Xatkit).

In order to set the bot up locally, we will use [ngrok](https://ngrok.com/download).

# Facebook for Developers

To setup the bot on your own Facebook page, you must first make a Developer account using your Facebook account and create an application.

1. Go to the Facebook for Developers page and login with your Facebook account.


1. Click on “My apps” and choose “Create App”. A popup should appear with 3 choices.


1. Choose the first one (“Manage Business Integrations”) and fill out the needed information. Press the “Create app ID”.


1. This should redirect you to a page with plenty of “products” to add to your application. Press “set up” on both the “Messenger” and “Webhooks” products.


1. Go to the Messenger product settings and create a new page for your bot in the “Access tokens” block. After this, press the “Add or Remove Pages” button and add your newly created page. When the whole process is over this is the page on which you will send and receive messages to the bot.

# Facebook Messenger platform and basic bot

After having setup your Facebook account and page,you will have to install and build the Xatkit Facebook Messenger platform.

1. Clone and install the Messenger platform using the following commands.

```
git clone -b develop https://github.com/xatkit-bot-platform/xatkit-facebook-messenger-platform.git
cd xatkit-facebook-messenger-platform
mvn clean install -DskipTests
```


2. Clone the bot example and navigate to the resources directory by using
```
git clone https://github.com/xatkit-bot-platform/xatkit-messenger-bot-examples.git
cd xatkit-messenger-bot-examples/MessengerBotBasic/src/main/resources
```

3. Once there, using your preferred text editor, create a file called “bot-private.properties” and copy the following text into it:

```
VERIFY_TOKEN_KEY=
ACCESS_TOKEN_KEY=
APP_SECRET_KEY=
```

> For the verify token key, you need to enter any random string. You will need to give this string to Facebook later.

> The access token key can be found by going to your Developer account, opening your Facebook application and moving to the “Messenger” product settings. In the “Access Tokens” block, next to your page should be a button called “Generate Token”. Copy that token and paste it next to the ACCESS_TOKEN_KEY (Without adding any quotation marks, just pasting the code given by facebook).
![image3](https://user-images.githubusercontent.com/44437548/96444867-b418bd00-1217-11eb-8489-a63dd2592cd7.png)

> You can find the app secret key by going to your developer accounts basic settings and press “show” in the app secret field and copying-pasting as you did with the access token key.
![image1](https://user-images.githubusercontent.com/44437548/96444847-ac591880-1217-11eb-8a81-2909396579af.png)

4. (Optional) If you want to send files, they will also be uploaded from this directory. By default, the FileManager will attempt to read a file called ```pic.jpg```.

5. Start the bot by running the following commands (from the directory /xatkit-messenger-bot-examples/MessengerBotBasic):

```
mvn clean compile
mvn exec:java -Dexec.mainClass="com.xatkit.example.MessengerBotBasic"
```

> The bot should now have started.


6. Open up ngrok and enter the following command:

```
ngrok http 5000
```

7. Copy the second “Forwarding” url (the one which starts with https). Go back to your Facebook applications “Messenger” products settings and navigate to the “Webhooks” block. Press the “edit callback url” button and enter the ngrok url and add “/messenger/webhook” to the end of the url. For the verify token add the string from your bot-private.properties verify_token_key value. After this you have to Edit the webhook fields and add the following: “messages, message_deliveries, messaging_postbacks, message_reads and message_reactions”.

The “Webhooks” block should look something like this:
![image2](https://user-images.githubusercontent.com/44437548/98233773-2b648580-1f68-11eb-817f-325927d17b74.png)

8. In order to send the bot messages and have it respond, you have to open your bots page and go to the "about" section. Press "send message" and the messaging box should popup. Now you should press on the page's/bot's name and click "Open in messenger" (Sending messages in facebook itself may not work, but on messenger it should be working).

![image3](https://user-images.githubusercontent.com/44434930/102080960-10631c00-3e18-11eb-981c-e248ff733009.png)


### The bot should now work! Here is an example of a few messages you can send it.
![image4](https://user-images.githubusercontent.com/44437548/99190111-66876580-276d-11eb-9eb6-b97667b630e3.png)

# A more advanced bidirectional example bot

Our platform can also handle bidirectionality between different platform, in our example bot we use Slack as the second platform.

The slack-messenger bot is located in the MessengerSlackHelperBotDesktop and MessengerSlackHelperBotMobile. The Desktop version is a bit more basic as it has some functionality deprecated because of the changes coming to Facebook Messenger API on the 16th of December of 2020. The "mobile" version has more of the functionality and should work on mobile and the desktop application (does not work on the web version on desktop).

The process to set both of these bots up is identical.

The main difference between these more advanced bots and the basic bot setup shown previously, is that the bot-private.properties has more parameters to be filled.

Go to the resources directory of either MessengerSlackHelperBotDesktop or MessengerSlackHelperBotMobile, whichever you choose.

Create the bot-private.properties file like in the previous bot and copy the following text to it:

```
VERIFY_TOKEN_KEY=
ACCESS_TOKEN_KEY=
APP_SECRET_KEY=
SLACK_TOKEN=
SLACK_CHANNEL=
SLACK_TEAM=
DIALOGFLOW_PROJECT_ID=
DIALOGFLOW_CREDENTIALS_PATH=
DIALOGFLOW_LANGUAGE=
DIALOGFLOW_CLEAN_ON_STARTUP=
POSTPROCESSORS=
```

The first three fields are your Facebook token keys which again are done exactly as in the more basic bot.

For the Slack token, you should follow the [following guide by Xatkit](https://github.com/xatkit-bot-platform/xatkit/wiki/Deploying-on-Slack).
The Slack_Channel and Slack_Team fields can be found by copying the parts of the slack URL of the workspace and channel you are in (team is in red and channel in blue on the following screenshot).

![image5](https://user-images.githubusercontent.com/44434930/102080655-8450f480-3e17-11eb-9d16-67e3cb65452e.png)

For the DIALOGFLOW_PROJECT_ID and DIALOGFLOW_CREDENTIALS_PATH you should follow [this Xatkit guide](https://github.com/xatkit-bot-platform/xatkit/wiki/Integrating-DialogFlow).

The rest of the properties we suggest to fill in this way:

```
DIALOGFLOW_LANGUAGE=en-US
DIALOGFLOW_CLEAN_ON_STARTUP=true
POSTPROCESSORS=EnglishSentiment
```

If you want your bot to use another language, it may face some unseen issues.

After adding your bot-private.properties file to the bot's resources folder, you can just run the main method and use ngrok and facebook developer in order to run it. 
