**Note: Getting the user token can be painful, but I have a solution... Introducing the [TunaAuth](TunaAuth-Class) API!!!!**

## Usage

```js
const { TunaAPI } = require('voicemod');

let tuna = new TunaAPI();

tuna.on('login', () => {
  console.log('Logged in as '+tuna.user.profile.username);
})

tuna.login('VOICEMOD TUNA TOKEN HERE');
```

## Methods

`login( token: String ): Void` - Login to the tuna api

## Values

`tts`: [TunaTextToSpeech](TunaTextToSpeech-Class)

`user`: [TunaUser](TunaUser-Class)

## Events

`login` - returned the the user is logged in