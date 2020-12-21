**YoutubeComment(): Return A Fake Youtube Comment With 2k Likes & White Theme**

- Main:  
_Image_
- Options:  
_Name (String)_, _Image (png)_, _Comment (String)_, _Color_

### Example

```js
const Data = await Random.YoutubeComment({ Name: "Name Here", Image: "Image Link Here", Comment: "Comment Here", Color: "Color Here" });
return message.channel.send(Data);
```