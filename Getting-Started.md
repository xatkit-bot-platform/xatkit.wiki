This article presents the core concepts allowing to define and run bots with Xatkit.

**Objectives**
- Understand how simple intents are specified with the Xatkit language
- Understand how intents can be combined to actions to create a bot execution scenario
- Improve the [GreetingsBot](https://github.com/xatkit-bot-platform/xatkit-examples/tree/master/GreetingsBot) with custom intents and execution scenario

*Xatkit Tip: check your installation*
> To complete this tutorial you need to have a local installation of Xatkit as well as the Xatkit Eclipse plugins installed in your Eclipse IDE. You can check the [installation instructions](https://github.com/xatkit-bot-platform/xatkit-releases/wiki/Installation) to know how to setup your Xatkit environment.

## Open the *GreetingsBot* example

The GreetingsBot is a bot example embedded with [Xatkit releases](https://github.com/xatkit-bot-platform/xatkit-releases/releases). You can open it in Eclipse by importing the Eclipse project located in  `xatkit/examples/GreetingsBot`.

Once imported, Eclipse should show the following content in your *Package Explorer*:

![Imported GreetingsBot Project](https://raw.githubusercontent.com/wiki/xatkit-bot-platform/xatkit-releases/img/greetings-bot-import-eclipse.png)

A Xatkit project is composed of *4 different types of file*:
- At least one `.intent` file containing the input matched by the bot
- An `.execution` file describing the bot's execution logic
- At least one `.properties` file containing execution-level information to deploy the bot
- `.xmi` files that are compiled from `.intent` and `.execution` files and should not be updated manually

## Open the GreetingsBot intent library

Open `GreetingsBot-Lib.intent`. Eclipse will use the Xatkit *intent editor* to present its content and you should see the following view:

![GreetingsBot Library](https://raw.githubusercontent.com/wiki/xatkit-bot-platform/xatkit-releases/img/greetings-bot-library-editor-eclipse.png)

*Xatkit Tip: Xtext pop-up*
> 
The first line defines the **name** of the *intent library*. The library name is used to identify the library, and provide useful auto-completion information in the other editors.

The rest of the file is composed of two **intents** that represent the user intentions the GreetingsBot responds to. Each intent contains a set of **inputs** which are examples of user input corresponding to the intent. Note that in this tutorial the bot is defined in English, but additional languages are also supported.

*Xatkit Tip: the more input examples the better!*
> Xatkit uses the intent's **inputs** to train its underlying intent recognition engine. Increasing the number of input examples will improve the quality of the recognition, leading to smarter and more accurate bots! 

