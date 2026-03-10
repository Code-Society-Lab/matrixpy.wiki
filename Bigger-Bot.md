# Bigger Bot
As your bot becomes bigger you might want to separate your code into individual modules rather than having all your bot into one big file. That's when `Extension` come in handy. 

Here's an example of file structure for your bot:
```
.
├─ bot
│  ├─ __init__.py
│  ├─ helpers.py
│  ├─ my_bot.py
│  └─ extensions
│     ├─ __init__.py
│     ├─ dev.py
│     ├─ moderation.py
│     └─ weather.py
```

The `bot` package contains everything related to your bot with it's entry point being `my_bot.py`. 
It imports all extensions and registers them. This is only a simple way to divide your code, but extension are flexible enough to give you the control over how you want to organize your project. 

## What is an `Extension`
An Extension is a mechanism that allows you to extend your bot into multiple modules. An extension can do everything a bot can do; you can register:
- Event Handlers
- Error Handlers
- Commands
- Groups
- Checks
- Cron tasks

And more

### How to Create an Extension
Bellow you can see a basic definition of the moderation extension, it defines two commands, `ban` and `kick` and an event handler for `on_member_ban`:
 
```python
from matrix import Extension, Context, Event
from bot.helpers import is_admin

extension = Extension("moderation")


@is_admin
@extension.command(description="Ban a member")
async def ban(ctx: Context, username: str) -> None:
    ...


@is_admin
@extension.command(description="Kick a member")
async def kick(ctx: Context, username: str) -> None:
    ...


@extension.event
def on_member_ban(event: Event) -> None:
    # delete recent user message
```

### How to Register Extensions
```python
from matrix import Bot
from bot.extension.moderation import extension as moderation_extension
from bot.extension.weather import extension as weather_extension
from bot.extension.dev import extension as dev_extension

bot = Bot(config="config.yml")


@bot.command(description="Respond with 'Pong!'")
async def ping(ctx: Context):
    await ctx.reply("Pong!")


bot.load_extension(moderation_extension)
bot.load_extension(weather_extension)

# we add this extension only in dev
if in_dev:
    bot.load_extension(dev_extension)

bot.start()
```
Now, your bot register three extensions, `moderation`, `weather` and `dev` (only in development).