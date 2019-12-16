This article details the contents of [Xatkit releases](https://github.com/xatkit-bot-platform/xatkit-releases/releases), how to install the framework, and how to check it is correctly configured.

**Objectives**
- Understand Xatkit releases' contents
- Install Xatkit and the Eclipse plugins
- Run and deploy the example bot

# Xatkit releases

Xatkit releases can be accessed on the [*releases* page of the xatkit-releases project](https://github.com/xatkit-bot-platform/xatkit-releases/releases). Each release contains two artifacts:
- **xatkit_X.Y.Z.zip**: the Xatkit runtime bundled with a list of preset platforms. The Xatkit runtime runs your digital assistants, store logs and monitoring information, and manages your assistant's deployment and life-cycle. 
- **xatkit-update-site_X.Y.Z.zip**: an Eclipse update site containing the Xatkit language editors. The editors allows to define intent libraries, platform specifications, and mix them in complex execution logic that can be executed by the Xatkit runtime. 

In addition, each release contains the following information as part of its description:
- A **release summary** highlighting the important updates, bugs fixed, and new features.
- The **list of platforms bundled** with the release, with links to the corresponding Github repositories.
- A link to an **online version of the Eclipse update site** that can be used to install/update Xatkit Eclipse plugins.
- A detailed **changelog**

*Xatkit Tip: release frequency*
> Xatkit is released every month (typically on the first Monday). Development versions can be downloaded using the [Xatkit Development Toolkit (XDK)](https://github.com/xatkit-bot-platform/xatkit-dev).

# Install Xatkit

## Requirements

**All systems**

- [JDK 8](https://www.java.com/en/download/).
- Eclipse Modeling Tools to install and edit Xatkit bots. Xatkit is developed on [Eclipse Modeling 4.11](https://www.eclipse.org/downloads/packages/release/2019-03/r/eclipse-modeling-tools).

**Windows**

- A bash interpreter (we recommend the one bundled with [Git for Windows](https://gitforwindows.org/))

Xatkit is also tested on *Ubuntu 18.04.2*, other Linux distributions are not officially supported.

## Install Xatkit Runtime

1- Download the `xatkit_X.Y.Z.zip` and `xatkit-update-site_X.Y.Z.zip` files from Xatkit [latest release](https://github.com/xatkit-bot-platform/xatkit-releases/releases).

2- Unzip `xatkit_X.Y.Z.zip`. This should create a directory named `xatkit`.

(*Note*: some releases may create a directory named `build` instead of `xatkit`, you can safely rename it if needed)

3- Setup the environment variables

**Windows**

Execute `xatkit/xatkit-install-windows.bat` with administrative rights.

*Xatkit Tip: check your environment variables*

> Open your bash interpreter and check that `echo $XATKIT` prints the path of the `xatkit` directory. If the printed value is empty you need to close your interpreter and open it again, the newly created environment variables will be reloaded.


**Ubuntu**

Give execution permissions to the installation script and execute it: 
```bash
cd xatkit
sed -i -e 's/\r$//' xatkit-install-linux.sh
chmod +x xatkit-install-linux.sh
./xatkit-install-linux.sh
```

*Note*: the `sed` command is required for Xatkit 3.0.0 because end of line characters were wrongly encoded in the released zip (see [this issue](https://github.com/xatkit-bot-platform/xatkit-releases/issues/12) for more information).

*Xatkit Tip: check your environment variables*

> Open your bash interpreter and check that `echo $XATKIT` prints the path of the `xatkit` directory. If the printed value is empty you can copy the `export XATKIT=<path to your xatkit directory>` command printed by the installation script and execute it.

*Xatkit Tip: Setup your `.bashrc` file*

> You can copy the `export XATKIT=<path to your xatkit directory>` command in your `~/.bashrc` file to make sure the environment variable is set every time you start a new shell.

## Install Xatkit Eclipse plugins

1- Open your Eclipse installation and navigate to `Help > Install New Software > Add > Archive`.

2- Select the zipped update site `xatkit-update-site_X.Y.Z.zip` downloaded previously. The update site contains a single feature grouping the different language editors. Select it and press `Next`.

![Eclipse Install Dialog](https://raw.githubusercontent.com/wiki/xatkit-bot-platform/xatkit-dev/img/install-eclipse.png)

*Xatkit Tip: online update site*
> Each release contains a link to an update-site URL you can use instead of the zipped one. 

3- A warning pop-up will appear, asking if you are sure you want to install unsigned content, click on `Install Anyway`.

4- Restart Eclipse and check the installation

Navigating to `Help > About Eclipse IDE > Installation Details > Installed Software`, and check that there is an entry named `Xatkit DSLs`.

# Check the installation

## Server-side installations

If you are installing Xatkit on a server you need to perform an extra step to configure Xatkit with the public URL that will be used by client applications to access it (by default Xatkit uses `http://localhost`). You can use the following commands to set the Xatkit `public_url` property to `http://example.com`: 
```
cd ../examples/GreetingsBot
echo 'xatkit.server.public_url = http://example.com' >> GreetingsBot.properties
```

This will make the bot available at the specified URL. Note that the [Xatkit wiki](https://github.com/xatkit-bot-platform/xatkit-releases/wiki/Xatkit-Options) provides additional options to configure the server (platform-specific options are also available in the corresponding platform page in the wiki)

## Run your first Xatkit bot

Congratulations, you are now ready to create and deploy Xatkit bots!

You can test your installation by navigating to the `xatkit/bin` directory and run the preset *GreetingsBot* example using the following command:

**Windows**

```bash
./start-xatkit-windows.sh ../examples/GreetingsBot/GreetingsBot.properties
```

**Ubuntu**

```bash
sed -i -e 's/\r$//' start-xatkit-linux.sh
chmod +x start-xatkit-linux.sh
./start-xatkit-linux.sh ../examples/GreetingsBot/GreetingsBot.properties
```

*Note*: the `sed` command is required for Xatkit 3.0.0 because end of line characters were wrongly encoded in the released zip (see [this issue](https://github.com/xatkit-bot-platform/xatkit-releases/issues/12) for more information).

The console will log some initialization information, and after a few seconds you should see the following message:

```bash
You can test your chatbot here http://localhost:5000/admin (note that the bots behavior can be slightly different on the test page than when it is deployed on a server)
```

Open your browser and navigate to http://localhost:5000/admin to test your deployed chat bot!

**Note**: if you are installing Xatkit on a server the logged message will contain the following pattern instead of the default localhost one: `<public_url>:5000/admin`. Navigate to this address to print and see your bot in action!

*XDK Tip: check the Greetings Bot definition*

> The deployed bot is defined in `xatkit/examples/GreetingsBot`. It contains basic intents and execution rules to test that the installation is working. You can check the [tutorial](https://github.com/xatkit-bot-platform/xatkit-releases/wiki/Getting-Started) to learn how bots are defined with the Xatkit language, or if you are already familiar with it you can take a look at the [documentation](https://github.com/xatkit-bot-platform/xatkit-releases/wiki) for additional information on Xatkit capabilities.  Note that the Greetings Bot relies on regular expressions to process user inputs, you can take a look at [this tutorial article]() to empower your bots with advanced Natural Language Processing and Machine Learning intent extraction.

![Greetings Bot Chatbox](https://raw.githubusercontent.com/wiki/xatkit-bot-platform/xatkit-releases/img/greetings-bot-chatbox-example.png)

# Deploy Xatkit as a systemd service (Optional)

The following instructions detail how to start Xatkit (with the *GreetingsBot* example) as a systemd service to run it automatically at system boot. In the following we assume that Xatkit is installed in `/opt/xatkit`.

1. Create a `/etc/systemd/system/xatkit.service` file, for example using nano:

```bash
sudo nano /etc/systemd/system/xatkit.service
```

2. Copy the example unit file below to the `/etc/systemd/system/xatkit.service` file:

```
[Unit]
Description=Xatkit service
Wants=network-online.target
After=network.target network-online.target

[Service]
Environment=XATKIT=/opt/xatkit
ExecStart=/bin/bash -c '${XATKIT}/bin/start-xatkit-linux.sh ${XATKIT}/examples/GreetingsBots/GreetingsBot/GreetingsBot.properties'
Type=simple
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

3. Enable the service:

```bash
sudo systemctl enable xatkit
```

4. Start the service for the first time:

```bash
sudo systemctl start xatkit
```