You can add your Xatkit bot to any web page you with thanks to our [Chat Widget](https://github.com/xatkit-bot-platform/xatkit-chat-widget). Go to the docs of the widget to learn about all the ways to customize the rendering of the widget but the TL;DR version is the following

- Download [xatkit.min.js](https://raw.githubusercontent.com/xatkit-bot-platform/xatkit-chat-widget/gh-pages/bundles/xatkit.min.js) and [xatkit.min.css](https://raw.githubusercontent.com/xatkit-bot-platform/xatkit-chat-widget/gh-pages/bundles/xatkit.min.css) and add them to the page
- Add ```<div id="xatkit-chat"></div>``` to the HTML
- Call the ```renderXatkitWidget``` with an optional JSON ``args``` parameter to configure the widget

### Example
```html
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My title</title>
    <link href="./assets/xatkit.min.css" rel="stylesheet">
</head>
<body>
<div id="xatkit-chat"></div>
<!-- <div id="my-id"></div> -->

<script src="assets/xatkit.min.js"></script>
<script>
   xatkit.renderXatkitWidget();
  //xatkit.renderXatkitWidget(args);
</script>
</body>
</html>
```

Also, you can always just look at the HTML page that displays the bot when [testing your installation](https://github.com/xatkit-bot-platform/xatkit/wiki/Build-Xatkit) and do the same on your own web page.

### Is your website a WordPress one?

If so, installation is even easier. Just download our [free WordPress chatbot connector plugin](https://xatkit.com/wordpress-chatbot-plugin-xatkit-connector/) and enter your bot URL in the WP plugin configuration options

<img src="https://xatkit.com/wp-content/uploads/2020/01/exampleWordPressChatbot.png" width="45%"/>  <img src="https://xatkit.com/wp-content/uploads/2020/01/SettingsWordPressChatbot.png" width="45%"/> 

### Is your website a Drupal one?

If so, just install the Integration plugin for Drupal. https://www.drupal.org/project/xatkit

We recommend the installation via composer:

```composer require drupal/xatkit```

Just enable the module and set the URL of your Xatkit server instance. Then, you can go to admin/config/xakit and customize the text, logo, colors, and position of your Xatkit widget as shown on the Drupal project page. 

<img src="https://www.drupal.org/files/project-images/xatkit-demo.png" width="45%"/>  <img src="https://www.drupal.org/files/project-images/xatkit-admin.png" width="45%"/> 


