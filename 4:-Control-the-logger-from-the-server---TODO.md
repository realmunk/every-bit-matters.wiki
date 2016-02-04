4: Control the logger from the server - TODO

4 - events from server and logger and client

Event source server
io.emit('speedtest:run')

Event handler i loggeren, kopier inne speedtest-kode

Kjør og se at det funker


emit event fra logger med history

Legge til event handler i serveren for history
sende ny event til client.js med beskjed om å vise dataene

Legg til event handler i client.js ok consol.log data.

I server, legg til emit on connect for å hente history hver gang en ny klient kobler seg på

Legge til en handler i loggeren som sender tilbake historien



Starting point:
> $ git checkout ass_3

1. Enable the web-server to control when the loggers run a speedtest

End point:
> Initiate a speed test through the server

Topics introduced:

* socket.io program flow