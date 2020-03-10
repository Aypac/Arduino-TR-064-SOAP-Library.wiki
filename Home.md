Welcome to the Arduino-TR-064-SOAP-Library wiki!

This is very early work-in-progress.

[Here](https://aypac.github.io/Arduino-TR-064-SOAP-Library/html/class_t_r064.html) you can find the documentation of the main class.

## How-To's
* [How to create your own API call](/Aypac/Arduino-TR-064-SOAP-Library/wiki/How-to-create-your-first-own-API-call)

## Q&A / Debugging
* [Q: How do I configure my router for first use?](https://github.com/Aypac/Arduino-TR-064-SOAP-Library/wiki/Q&A:-How-do-I-configure-my-Fritz!Box%3F) and different questions with same answer:
    * Q: I try to connect to my router, but getting a 503 error.
    * Q: None of the examples works!
* [Q: How to configure my router to be able to use DECT phones with this library?](/Aypac/Arduino-TR-064-SOAP-Library/wiki/Q&A:-I-want-to-use-DECT-phones-with-this-library,-but-it-is-not-working!) and different question with same answer:
    * Q: I want to use DECT phones with this library, but it is not working!
    * Q: The doorbell example does not work!
* [Q: My code is compiling, but not working. How can I debug it?](https://github.com/Aypac/Arduino-TR-064-SOAP-Library/wiki/Q&A:-My-code-is-compiling,-but-not-working.-How-can-I-debug-it%3F)

## Error-messages
From [first steps user guide](https://avm.de/fileadmin/user_upload/Global/Service/Schnittstellen/AVM_TR-064_first_steps.pdf), unless otherwise stated.
<table>
<tr><th>Code</th><th>Meaning</th><th>Note</th></tr>
<tr><td>500</td><td>Internal Server Error</td><td>Assumed from <a href="https://en.wikipedia.org/wiki/List_of_HTTP_status_codes">regular http error messages</a></td></tr>
<tr><td>503</td><td>service unavailable</td><td>The service may use HTTP status code 503 instead of 401 if too many unauthenticated requests from one client are made</td></tr>
<tr><td>401</td><td>unauthorized, unknown or obsolete action</td><td></td></tr>
<tr><td>402</td><td>number of arguments for an action is not as expected or an unexpected argument is used</td><td></td></tr>
<tr><td>606</td><td>Action not authorized</td><td>user is authenticated but has not the needed rights</td></tr>
<tr><td>866</td><td>second factor authentication required</td><td>action needs 2FA (not supported yet)</td></tr>
<tr><td>867</td><td>second factor authentication blocked</td><td>action needs 2FA (not supported yet)</td></tr>
<tr><td>868</td><td>second factor authentication busy</td><td>action needs 2FA (not supported yet)</td></tr>
</table>