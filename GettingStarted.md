# Getting Started

### Commands
1. **Create the command handler**

    ```js
    var Commands = new SimplerDiscord.CommandHandler("d!", { color: undefined, notfound: true }, 5000);
    ```
    [*Documentaton*](CommandHandler#constructor)
    <br>
2. **Create commands**

    ```js
    var PingCommand = new SimplerDiscord.Command("ping", null, "Ping the bot", Ping);
    var EchoCommand = new SimplerDiscord.Command("echo", true, "Echo the string", Echo);
    ```
    [*Documentation*](Command#constructor)
    <br>
3. **Regester the commands **

    ```js
    Commands.regester(PingCommand, "Utility Commands");
    Commands.regester(EchoCommand, "Fun Commands");
    ```
    [*Documentation*](CommandHandler#regester)

    

### Message replys


### CLI commands


### Delete Messages After Set Time


### Randomising messages


### Rate limits