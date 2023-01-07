Welcome to the discord-plugins-bot wiki!
You can learn how to install and use this template to create your discord bot.

# Install the bot
As this bot is a template, you can create your own repo by this using this one as the base.
To do this, you need to click on 'Use this template' on the main page of this repo and it will open a new repo page.
![image](https://user-images.githubusercontent.com/57876297/211160062-b8c27e01-806e-4dea-b27f-859a894e6e46.png)

Once you have your repository created and cloned on your pc, you need to install all the modules used by the template.
You just need to start `npm install` to install them.

You then need to add your bot's token to the config.json file and add the id of the server that you will use to develop the bot and you can start the bot.

# Upload the commands to discord.
To upload the commands, you need to start the bot manually (not using a npm script) with `node dist/index.js [option]` (you need to be in the root folder of the project).
The available options are:
- '-l': upload the commands to the dev server.
- '-L': upload the commands to all the servers.

# Create a plugin
In order to create a plugin, you only need to add a folder in the `src/plugins` folder.

## Create an event listener
If you do not have an `events` folder in your plugin, then create it.
Then you only need to create a new file with a name of your choice (name it after the event as it is easier to know what it does) and add the following template in it.

### Typescript
```
import { Bot } from '@lib/bot';

export const name = 'your_event_name';

export async function execute(your_event_args, client: Bot) {
}
```

### Javascript
```
async function execute(your_event_args, client) {
}

module.exports = {
    name: 'your_event_name',
    execute
}
```

The `client` parameter is optionnal and can be removed from the function definition.

## Create a command
The process to create a command is the same than for an event.
You need to create a `commands` folder in your plugin and then add a file for your command and fill it with the following template.
### Typescript
```
import { Bot } from '@lib/bot';
import { SlashCommandBuilder }from 'discord.js';

export const data = new SlashCommandBuilder();

export async function execute(interaction: CommandInteraction, client: Bot) {
}
```

### Javascript
```
import { SlashCommandBuilder } from 'discord.js';

const command = new SlashCommandBuilder();

async function execute(interaction, client) {
}

module.exports = {
    data: command,
    execute
}
```
