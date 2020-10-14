**Recaptcha(String, EmbedColor):** Return A Fake Generated Recaptcha Image

Response:
Image, Timestamp

Embed Color Optional: Yes

Usage:
```js
  let Recaptcha = await Random.Recaptcha("Click On Empty Box", "BLUE");
  message.channel.send(Recaptcha);
```