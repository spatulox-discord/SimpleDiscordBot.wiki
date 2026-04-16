## Overview
The framework provide a message and an interaction wrapper


## Message Wrapper


### Usage
```ts
Bot.message.send()
Bot.message.sendDM()
```

## Interaction Wrapper

### Usage
```ts
Bot.interaction.send()
Bot.interaction.reply()
Bot.interaction.followUp()
Bot.interaction.defer() // result in a deferReply() or deferUpdate(), depend of the interaction
Bot.interaction.update()
```