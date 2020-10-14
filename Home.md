Welcome to the srod-v2 wiki!

Something Random On Discord V2!

# Usage
```js
const Discord = require("discord.js");
const Random = require("srod-v2");
const client = new Discord.Client();

client.on("ready", () => {
    console.log("Bot Is Ready With Srod-v2!");
});

client.on("message", async message => {
    if (message.content.toLowerCase() === "meme") {
        let Meme = Random.GetMeme();
        return message.channel.send(Meme);
    }
});

client.login("Put Your Epic Bot Token Here!");
```
![](https://cdn.discordapp.com/attachments/763294769974607912/763295959761289246/unknown.png)

## Information

- All Functions Return Data As JSON Embeds (Discord Message Embeds)
- Color Information - Use CAPS For Name (Blue : BLUE , Orange : ORANGE) , Black If Your Provided Color Is Invalid , Embed Color Will Be Random If No Color Provided!