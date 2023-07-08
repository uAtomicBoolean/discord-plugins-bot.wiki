In order to create a plugin, you only need to add a folder in the `src/plugins` folder (ex: levels).  

## Create an event listener
If you do not have an `events` folder in your plugin, then create it.  
Then you only need to create a new file with a name of your choice (name it after the event as it is easier to know what it does) and add the following template in it.

```ts
import { Bot } from '@lib/bot';

export const name = 'your_event_name';

export async function execute(your_event_args, client: Bot) {
}
```

The `client` parameter is optionnal and can be removed from the function definition for both languages.  

## Create a command
The process to create a command is the same than for an event.  
You need to create a `commands` folder in your plugin and then add a file for your command and fill it with the following template.

```ts
import { Bot } from '@lib/bot';
import { SlashCommandBuilder } from 'discord.js';

export const command = new SlashCommandBuilder();

export async function execute(interaction: CommandInteraction, client: Bot) {
}
```

## Add the init file
The `init.ts` or `init.js` file is a file that contains some variables and an initialization function that will be interpreted by the bot while loading the plugins. This function is optionnal.  

```ts
import { Bot } from '@lib/bot';

export const enabled = true;

export async function init(client: Bot) {
}

```

## Why can't I create a `interactionCreate` event handler ?
If you try to create a new handler for this event, the bot will stop the execution when loading the plugins.  
It does this to avoid a bug where the interactions are executed multiple times because of multiple `interactionCreate` events handler.  
However, an handler for this event is already present in the `base` plugin and you can modify it to add other interactions as it only executes the application commands.  

If you still want to create new handlers, you can pass the `CHECK_INTERACTION_CREATE_HANDLER` constant to `false` in the `lib/config.ts` file. It will remove the check when loading the plugins hence allowing you to add a `interactionCreate` event handler in your plugins.