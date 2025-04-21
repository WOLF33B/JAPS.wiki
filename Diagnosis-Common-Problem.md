# Debugging Common Problem(W.I.P)
### Crash at boot
Q:the software crash with error "A referral was returned from the server"
A:this crash cause by developer mistake causing 3/10 tester have this error, on some older version. please update to at least version 0.0.0.3
Q:the software crash after i launch it
A:this program required you to have vcruntime140. please install it first if not already
Q:it still crash after i install vcruntime140
A:please open cmd at program location then run the program from cmd and check if error solution is available. if not please report the bug

### page blank with error
Q:after i start. localhost show blank page.
A:check console to see if your "Microsoft Visual C++ Redistribution" is on newer version.

### page loaded but with error
Q:the page load but it said error 404/403 or generic error.
A:check if you load the proper project folder. if so make sure by default, do not add .php at the end of it. example localhost/index.php or 127.0.0.1/index.php, instead only write 127.0.0.1 or localhost, unless you have other file than index example 127.0.0.1/mypage.php
