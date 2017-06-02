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

4. **Run the commands**

    ```js
        client.on('message', msg => {
            Commands.handle(msg);
            Messages.handle(msg);
        })
    ```
    [*Documentation*](CommandHandler#hanlde)

### Message replys


### CLI commands


### Delete Messages After Set Time


### Randomising messages


### Rate limits