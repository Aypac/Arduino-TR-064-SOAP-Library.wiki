1. Requests are sent in [XML-format](https://en.wikipedia.org/wiki/XML) via [http-get](https://www.w3schools.com/tags/ref_httpmethods.asp).
2. First request is to get some basic information (no authentication) and a so-called nonce ("challenge")
2. Some of this basic static information as well as your username and password are [MD5-hashed](https://en.wikipedia.org/wiki/MD5). This generates a "secret code", from which the password cannot easily be learnt. This only happens once (as long as you keep your µC powered).
3. It uses this "secret", adds the nonce and hashes it again ("auth code"). From this the secret cannot easily be learnt.
4. It sends an actual request with this double-hashed code. In the request, there is the info you wanted (hopefully :P) and a new nonce.
5. Repeat from 3 for any further requests. This happens, as the code can be intercepted (http is not encrypted). Like this, it is hard to learn the secret and you need it to generate a unique code for each request (as the nonce is always different).

For more, consult the manuals with the [definition](https://www.broadband-forum.org/technical/download/TR-064.pdf) and [description](https://avm.de/fileadmin/user_upload/Global/Service/Schnittstellen/AVM_TR-064_first_steps.pdf).

An illustration of this is given on [this website](http://aypac.de/tr064_nonce.php?realm=_&uid=_&pw=_&sn=_) (just replace the `_` in the URL accordingly) (if you trust me enough (of change passwords in-between)).