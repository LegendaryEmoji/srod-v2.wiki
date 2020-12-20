**GetAnimalImage(): Return A Random Animal Image (If Not Selected)**

- Main:  
_Image_
- Options:  
_Animal (String, [Available](https://hatebin.com/rydnptlyvn))_, _Color_

### Example

```js
const Data = await Random.GetAnimalImage({ Animal: "Animal Name Here", Color: "Color Here" });
return message.channel.send(Data);
```