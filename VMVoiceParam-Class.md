While technically not a class within this library, I thought i'd document this

Note: this is exactly how voicemod formats it as I recive it

## Format

VMVoiceParam is formatted as an object

This object contains more objects, with the keys being the name of the voice parameter

Example:

```json
{
  "_Master Volume": {
    "name": "_Master Volume",
    "default": 1,
    "maxValue": 2,
    "minValue": 0,
    "displayNormalized": true,
    "typeController": 0,
    "value": 1
  }
}
```