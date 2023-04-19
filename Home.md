Welcome to the discord-plugins-bot wiki!
You can learn how to install and use this template to create your discord bot.

# Install the bot
As this bot is a template, you can create your own repo by this using this one as the base.
To do this, you need to click on 'Use this template' on the main page of this repo and it will open a new repo page.
![image](https://user-images.githubusercontent.com/57876297/211160062-b8c27e01-806e-4dea-b27f-859a894e6e46.png)

Once you have your repository created and cloned on your pc, you need to install all the modules used by the template.
You just need to start `npm install` to install them.  
It is hugely recommended to update the packages to avoid any vulnerabilities.  

You then need to add your bot's token to the config.json file and add the id of the server that you will use to develop the bot and you can start the bot.

# Upload the commands to discord.
To upload the commands, you need to start the bot manually (not using a npm script) with `node dist/index.js [option]` (you need to be in the root folder of the project).
The available options are:
- '-l': upload the commands to the dev server.
- '-L': upload the commands to all the servers.

[How to create a plugin](./Create-a-plugin)
