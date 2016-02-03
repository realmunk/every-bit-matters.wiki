![architecture](/img/ark_all.png)

Wire logger, server and client with socket.io. Display results with console.log.

Topics introduced:

* socket.io
* basic security

Steps:

* Server legg til io og http
* Skriv connect med console.log

```javascript
var express = require('express');
var app = express();
var http = require('http').Server(app);
var io = require('socket.io')(http);
var port = process.env.PORT || 3000;

io.on('connect', function (socket) {
    console.log('a user connected..');
});

app.use(express.static('client'));

http.listen(port, function () {
    console.log('Server running on http://localhost:' + port + '/');
});
```

Legg til socket.io i html pluss client.js

Skriv console.log når connected

I client.js
```javascript

var io = io();

io.on('connect', function() {
	console.log('Connected to server');
});
```

npm install socket.io-client
Legg til socket io i logger
Legg til kode for connect

Kjør opp server, client og logger og se at alt logger til konsoll.
