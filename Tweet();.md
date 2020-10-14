**Tweet(OwnerName, Tweet, EmbedColor):** Return A Fake Generated Tweet Image

Response:
Image, Timestamp

Embed Color Optional: Yes
Can Set Avatar: No

Usage:
```js
  let Tweet = await Random.Tweet("Legendary Emoji", "Hello, I Am Legendary Emoji!", "BLUE");
  message.channel.send(Tweet);
```