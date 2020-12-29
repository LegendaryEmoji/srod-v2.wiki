Welcome to the srod-v2 wiki!

### Information

- All Functions Return Data As JSON Embeds (Discord Message Embeds), But You Can Get Only Main Thing With ResultOnly Option.
- To Change Color, Add Option To Function | ({ Color: <Color> }) | Black If Provided Color Is Invalid
- You Will See All Functions Name In Right Side, Click On It For That Function Information
- Join Support Server For Help
- Have A Nice Day/Night :D

### Get Only Result
Example Name: [MCUserID();](https://github.com/LegendaryEmoji/srod-v2/wiki/MCUserID();)  
Note: You Can Use This For All Functions
```js
const Data = await Random.MCUserID({ UserName: "Skeppy", Color: "BLUE", ResultOnly: true });
return message.channel.send(Data);
```