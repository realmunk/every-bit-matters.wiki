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

*