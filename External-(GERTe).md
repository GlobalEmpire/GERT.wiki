Name System request (GENS)
`GENS %version%\r\n
%destination% %origin%\r\n\r\n`

GENS Responses:
* Successful
`GENS %version%\r\n
FOUND: %ip%\r\n\r\n`

* Not Found
`GENS %version%\r\n\
ERR: NOT FOUND\r\n\r\n`

* Timed Out Error
`GENS %version%\r\n
ERR: TIMEDOUT\r\n\r\n`

* Unsupported Version
`GENS %version%\r\n
ERR: NOT COMPATIBLE\r\n\r\n`

* Format Error
`GENS %version%\r\n
ERR: MALFORMED REQUEST\r\n\r\n`

* Header Error
`HTTP/1.1 400 Bad Request\r\n
GENS %version%\r\n
ERR: NOT GENS\r\n\r\n`