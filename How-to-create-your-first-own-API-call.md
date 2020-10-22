**Prerequisite:** you have established a connection to your Fritz!Box and the library object is called _connection_.


Start at https://192.168.179.1:49443/tr64desc.xml (assuming the default IP for your fbox) to find an overview over the services available on your fritz!box [API](https://en.wikipedia.org/wiki/Application_programming_interface). Most browsers should display a [XML](https://en.wikipedia.org/wiki/XML)-structure. Then go to the service-element containing the serviceType-tag with a content that sound like what you want. I.e. 'urn:dslforum-org:service:WANDSLInterfaceConfig:1'. Next, check the value of the associated SCPDURL-tag. I.e. '/wandslifconfigSCPD.xml', so if you head over to https://192.168.179.1:49443/wandslifconfigSCPD.xml you see what actions are available on this service. You see for instance, that in this case there is a service called 'GetInfo', so I know I could call this service with

    connection.action("urn:dslforum-org:service:WANDSLInterfaceConfig:1", "GetInfo", params, a, req, b);

Now, just calling that action will probably not do any good. I want to get certain information (arguments) from that service, so I put together the req array. This looks like this:

    String req[][2] = {{"argumentName1",""},{"argumentName2", ""},...};
    b = 2 //or whatever number of arguments you are requesting

where the _ArgumentName_ is one of the name-elements inside one of the argument-elements inside the argumentList-element of the action that I chose above (and where the direction is 'out'). The empty string behind the _argumentName_ is filled with the value of the associated variable when calling the _action_ command.

Some action also take input parameters (like when you want to change the password of your WIFI), which then would be marked by a direction tag with the value 'in'. This is then done in a similar fashion with

    String params[][2] = {{"argumentName1","value1"},{"argumentName2","value2"}, ...};
    a = 2 //or whatever number of arguments you are passing

the full command would then be
    
    String params[][2] = {{"argumentName1","value1"},{"argumentName2","value2"}, ...};
    a = 2 //or whatever number of arguments you are passing
    String req[][2] = {{"argumentName1",""},{"argumentName2", ""},...};
    b = 2 //or whatever number of arguments you are requesting
    connection.action("service name", "action name", params, a, req, b);


**%TODO: Add concrete example**

**%TODO: Add example of reading out the result**

**%TODO: add troubleshooting section**

**Note: ** it helps for this section to understand [how the TR 064 protocol works](https://github.com/Aypac/Arduino-TR-064-SOAP-Library/wiki/How-does-the-TR-064-protocol-work%3F), but is not strictly required.

To debug, you can try to send manual requests from your browser to the API and check if the fbox gives the right replies. I used to do this when developing this library, using some SOAP browser add-on. If you trust me enough (of change passwords in-between), you can generate the required auth codes with [this website](http://aypac.de/tr064_nonce.php?realm=_&uid=_&pw=_&sn=_) (just replace the `_` in the URL accordingly).