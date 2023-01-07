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


## Add the init file
The `init.ts` or `init.js` file is a file that contains some variables and an initialization function that will be interpreted by the bot when the plugins are loaded.  
### Typescript
```
import { Bot } from '@lib/bot';

export const enabled = true;

export async function init(client: Bot) {
}

```

### Javascript
```
export const enabled = true;

export async function init(client) {
}
```