## Installing cottage 
Run `npm install --save cottage` in your project directory.

## Creating a server
Here are some basic Hello, world! example:
```js
'use strict'; // unnecessary in Node v6

const cottage = require('cottage');

const app = cottage();

app.get('/', function*(req, res) {
    return "Hello, world!";
});

app.listen(8080);
```