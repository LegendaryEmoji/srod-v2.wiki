**MCUserID(): Return Minecraft User Account ID**

- Main:  
_Text_
- Options:  
_ID (String)_, _Color_

### Example

```js
const Data = await Random.MCUserID({ UserName: "Username Here", Color: "Color Here" });
return message.channel.send(Data);
```