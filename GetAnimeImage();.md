**GetAnimeImage(): Return A Random Anime Related Image (If No Option Provided)**

- Main:  
_Image_
- Options:  
_Anime (String, [Available](https://hatebin.com/wizciwbpgf))_, _Color_

### Example

```js
const Data = await Random.GetAnimeImage({ Anime: "Anime Here", Color: "Color Here" });
return message.channel.send(Data);
```