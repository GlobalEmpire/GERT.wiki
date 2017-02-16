### Name System request (GENS)
`GENS %version%\r\n
%destination% %origin%\r\n\r\n`

### GENS Responses:
* **Successful**
`GENS %version%\r\n
FOUND: %ip%\r\n\r\n`

* **Not Found**
`GENS %version%\r\n\
ERR: NOT FOUND\r\n\r\n`

* **Timed Out Error**
`GENS %version%\r\n
ERR: TIMEDOUT\r\n\r\n`

* **Unsupported Version**
`GENS %version%\r\n
ERR: NOT COMPATIBLE\r\n\r\n`

* **Format Error**
`GENS %version%\r\n
ERR: MALFORMED REQUEST\r\n\r\n`

* **Header Error**
`HTTP/1.1 400 Bad Request\r\n
GENS %version%\r\n
ERR: NOT GENS\r\n\r\n`

### GERTe Default Server Operation:

**Database:**
The database from the repository should be kept up-to-date in a fully formatted form.
The list of GERT numbers and the associated IP address is located in _database.txt_ and is a list of key-value pairs.
Invalid text is ignored. Missing file causes server to exit on load. Example file:
`000-0000 = 0.0.0.0
000-0001 = 127.0.0.1
This text is ignored. It's neither GERT Number nor IP address`

**Log:**
The text "_Initialization_" signifies starting of the program, left most number in brackets is the timestamp (straight from the OS, for Windows it's Unix time, otherwise it's date/difftime) whilst after initialization messages are tagged with a boxed letter signifying importance.
`[I] = Info
[W] = Warning
[E] = Error
[C] = Crashed`

**Execution:**
On startup the server will request a LOCAL port to operate on (using all IP addresses assigned to the computer) and will start the listening server on this port. Log messages besides crash information is output onto the console. Pressing the control-c combination will terminate the server safely. The server's connection buffer is 10 clients, it operates on one client at a time, and permits no more than 10 seconds per client connection total. The server performs two operations requiring client input per connection, each has a time limit of 5 seconds and taking less than 5 seconds does not add time to the next operation.

### Important Note:
Depending on server load and hardware specifications, it is highly recommended to increase the buffer from 10. This low number could potentially be filled easily, blocking further connections until processed. This is a viable attack vector if not increased.
Only in rare circumstances is 10 reasonable. The default is 10 for no good reason.