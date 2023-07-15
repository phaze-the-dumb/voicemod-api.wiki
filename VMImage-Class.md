## Usage

```js
voice.getImage('default')
  .png()
  .toFile('voice.png');
```

## Methods

`editor( type: String ): Sharp` - Takes a string either "default", "selected" or "transparent" and returns a [sharp](https://www.npmjs.com/package/sharp) instance for editing the image, useful if you are trying to format the image into a png or other file type

`getRawBitmap( type: String ): BitmapBuffer` - Takes a string either "default", "selected" or "transparent" and returns a buffer containing the bitmap image

## Values

`hasData`: Bool

`default`: Base64 String

`selected`: Base64 String

`transparent`: Base64 String