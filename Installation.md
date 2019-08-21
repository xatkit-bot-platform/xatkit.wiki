Xatkit is composed of two artifacts: a language editor available as a collection of eclipse plugins, and a runtime engine implemented in java. In this tutorial we show how to install these components and check they are correctly configured.

*Duration: 10 minutes*

## Install Xatkit / Jarvis Eclipse plugins

Xatkit Eclipse plugins are developed on top of the **Eclipse Modeling Platform 2018-09**, that can be downloaded from the official [Eclipse website](https://www.eclipse.org/downloads/packages/release/2019-03/r/eclipse-modeling-tools). Note that previous versions of Eclipse should work, but are not officially supported.

The plugins are bundled in an Eclipse update site. You can paste [this link](https://xatkit-bot-platform.github.io/xatkit-docs/releases/v2.0.0/update/) to the `Help > Install New Software >Work with` field. This will display the *Jarvis category*, that contains a single feature *Jarvis DSLs*. Select the feature and click `Next`.

> You can alternatively download the zipped version of the update site [here](https://github.com/xatkit-bot-platform/xatkit/releases/download/Latest/xatkit-update-site_2.0.0.zip)

![Xatkit Plugins Installation](img/eclipse-update-xatkit.png)

Eclipse will compute the dependencies and present a summary of the installation (since the feature is self-contained this summary should only contain the one selected before), click on `Next`,  accept the terms of the license, and click on `finish`.

**Note:** Xatkit Eclipse plugins are released under the [EPL v2 license](https://www.eclipse.org/legal/epl-2.0/).

During the installation a warning pop-up will appear, asking if you are sure you want to install unsigned content, click on `Install Anyway`.

Once done, restart your Eclipse. You can check that the Xatkit DSLs have been installed correctly by navigating to `Help > About Eclipse IDE > Installation Details > Installed Software`, and check that there is an entry named `Jarvis DSLs`.

![Installed Xatkit DSLs](img/installed-xatkit-dsls.png)



## Download Xatkit Execution Engine

Xatkit execution engine is packaged as a standalone `jar` application that can be downloaded [here](https://github.com/xatkit-bot-platform/xatkit/releases/download/Latest/xatkit_2.0.0.jar). You can check that the framework's requirements are fulfilled by running 

```bash
$ java -jar xatkit.jar
```

(if needed, replace xatkit.jar with the exact name of your xatkit jar file)

This should output the following error, because Xatkit requires a configuration file to deploy the chatbot. This will be the topic of the [next part of the tutorial](Getting-Started).

```bash
Cannot start Xatkit, please provide as parameter the path of the Xatkit configuration file to use (You can check our online tutorial to learn how to setup a bot using Xatkit here: https://github.com/xatkit-bot-platform/xatkit/wiki/Deploying-chatbots)

```

**Note:** Xatkit requires Java 8, you can download it from the [Oracle website](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). Support later Java versions is planed for a future release (see [this issue](https://github.com/xatkit-bot-platform/xatkit/issues/107) for more information).

Click [here](Getting-Started) to continue this tutorial and create your first bot with Xatkit!