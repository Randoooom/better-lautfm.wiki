## Installation
To install the library just run  
``` bash
npm install --save better-lautfm
```
## Typescript definitions
This library is written in Typescript, all `js` files got the belonging `.d.ts` file and all types should get detected automaticly.

## Basic usage
The lib is mostly asynchronous, so you need to take care of all pending promises and possible needed top-level-awaits.
In this example, we request the current server status from laut.fm:

```ts
import LautFM from 'better-lautfm'

// needed for top level await
async function start() {
  const running = await LautFM.isServerRunning().then(value => value)
  
  if(running) console.log('Server is up!')
  else console.log('Bad news... the server is down')
}

start()

```

More examples are in the documentation of the affected function.
