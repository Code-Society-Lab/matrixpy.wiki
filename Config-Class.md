# Config Class Documentation

This page provides the documentation of the Config class, which serves as a configuration handler for Matrix client settings. It explains the purpose of the class, its constructor parameters, attributes, methods, and common usage patterns. Use this documentation to understand how to integrate and customize the Config class within your own Matrix‐based bot.

### Overview

The Config class centralizes all configuration related to connecting and authenticating with a Matrix server. It supports:
- Your homeserver or a default homeserver URL (https://matrix.org)
- User identification via Matrix user ID (username)
- Authentication through either a password or an access token
- A command prefix for bot interactions (default: !)
- Loading settings from a YAML file

In essence, you can either supply settings directly via keyword arguments when instantiating Config, or keep them in a YAML file and load them at runtime. If both are provided, values passed via **kwargs will act as defaults until overridden by the YAML file.

### Usage Ex
Below are four common patterns for instantiating and configuring your bot. The first example uses direct keyword arguments, the second example loads settings from a YAML file through the `Config` instance, the third example uses keyword arguments directly through the `Bot` instance, and the fourth example loads the settings from a YAML file through the `Bot` instance.
```py
from matrixpy import Bot, Config

# 1st way
config = Config(username="@my-bot:matrix.org", password="my_secure_password")
bot    = Bot(config)

# 2nd way
config = Config(config_path='examples/config.yaml')
bot    = Bot(config)

# 3rd way
bot = Bot(username="@my-bot:matrix.org", password="my_secure_password")

# 4th way
bot = Bot('examples/config.yaml')
```
> [!NOTE]
>
> By default, homeserver is `https://matrix.org`. If you run your own Matrix instance, make sure to override this to avoid unexpected behavior.

If you are using a YAML file to load your settings, your file would look like this:
```yaml
HOMESERVER: "your_matrix_homeserver(default to https://matrix.org)"
USERNAME: "your_bot_username"
PASSWORD: "your_Password"
TOKEN: "your_optional_token" # If you prefer tokens over passwords
PREFIX: "your_custom_prefix(default to !)"
```

> [!IMPORTANT]
>
> If neither `PASSWORD` nor `TOKEN` is supplied (either via `kwargs` or `YAML`), your bot will fail to log into Matrix.
