## Usage

```js
let voice = tuna.tts.voices.find(x => x.name === 'Haley');
let effect = tuna.tts.effects.find(x => x.name === 'Pilot');

let tts = await voice.text('Hello World!', effect);
console.log(tts);
```

## Values

`voices`: Array<[TunaVoice](TunaVoice-Class)>

`effects`: Array<[TunaEffect](TunaEffect-Class)>