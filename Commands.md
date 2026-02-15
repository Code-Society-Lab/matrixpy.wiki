# What is a Command
A command is a Python coroutine function decorated with `@bot.command()` that is automatically registered by the bot. When an incoming message starts with the configured command prefix (default: `!`).

This makes commands a convenient way to build interactive bot features.

# Registering Commands

### Basic Usage
To register a command, decorate an async function with `@bot.command()`:
```python
@bot.command()
async def ping(ctx: Context):
    await ctx.send("Pong!")
```
- By default, the command name is the function name (`ping` above).
- Commands must be async functions.

If you want the command name to differ from the function name, pass a name parameter:
```python
@bot.command(name="hello")
async def greet(ctx: Context):
    await ctx.send("Hi there!")
```

### Optional Command Properties
Commands support a few optional properties to customize behavior:

`name`: You can explicitly name a command:

# Arguments & Parsing
Commands can define parameters just like normal Python functions. Matrix.py will parse the message arguments and pass them to your handler:
```python
@bot.command()
async def say(ctx: Context, text: str):
    await ctx.reply(text)
```

User message:
```
!say Hello!
```
The text parameter receives Hello!.

