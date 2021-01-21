[![License Badge](https://img.shields.io/badge/license-EPL%202.0-brightgreen.svg)](https://opensource.org/licenses/EPL-2.0)
[![Build Status](https://travis-ci.com/xatkit-bot-platform/xatkit-chat-platform.svg?branch=master)](https://travis-ci.com/xatkit-bot-platform/xatkit-chat-platform)

Generic messaging actions which can be deployed on various platforms.

## Known Concrete Platforms

The chat platform is **abstract**, meaning that its providers and actions must be bound to a concrete platform when deploying the bot (this binding is done in the [configuration options](#options)). The known concrete platforms extending the chat platform are provided below:
- [Xatkit Slack Platform](https://github.com/xatkit-bot-platform/xatkit-slack-platform): deploy the bot on [Slack](https://slack.com)
- [Xatkit Discord Platform](https://github.com/xatkit-bot-platform/xatkit-discord-platform): deploy the bot on [Discord](https://discordapp.com)
- [Xatkit React Platform](https://github.com/xatkit-bot-platform/xatkit-react-platform): deploy the bot in a [web-based chat box](https://github.com/xatkit-bot-platform/xatkit-react)

## Event and Actions for this platform
Refer to [Chat Platform repository](https://github.com/xatkit-bot-platform/xatkit-chat-platform) for the details