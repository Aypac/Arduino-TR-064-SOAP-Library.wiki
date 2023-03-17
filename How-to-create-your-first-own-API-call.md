**Prerequisite:** you have established a connection to your Fritz!Box and the library object is called _connection_.


Start at https://192.168.179.1:49443/tr64desc.xml or http://192.168.179.1:49000/tr64desc.xml (assuming the default IP for your fbox) to find an overview over the services available on your fritz!box [API](https://en.wikipedia.org/wiki/Application_programming_interface). Most browsers should display a [XML](https://en.wikipedia.org/wiki/XML)-structure. Then go to the service-element containing the serviceType-tag with a content that sound like what you want. I.e. 'urn:dslforum-org:service:WANDSLInterfaceConfig:1'. Next, check the value of the associated SCPDURL-tag. I.e. '/wandslifconfigSCPD.xml', so if you head over to https://192.168.179.1:49443/wandslifconfigSCPD.xml you see what actions are available on this service. You see for instance, that in this case there is a service called 'GetInfo', so I know I could call this service with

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

## Debug / Test requests manually

To debug, you can try to send manual requests from your browser to the API and check if the fbox gives the right replies. I used to do this when developing this library, using the built-in developer tools of firefox (Tab `Network` and then the little `+` in the bar=New request).
Your first request should be to the `controlURL` of the service you want to call (see above) in the `tr64desc.xml`. I usually use `http://192.168.178.1:49000/upnp/control/wancommonifconfig1`. In that case, I use the following XML as the body:
```
<?xml version="1.0"?>
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" s:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
 <s:Header>
  <h:InitChallenge xmlns:h="http://soap-authentication.org/digest/2001/10/" s:mustUnderstand="1">
   <UserID>user_ID</UserID>
  </h:InitChallenge >
 </s:Header><s:Body>
  <u:GetCommonLinkProperties xmlns:u="urn:dslforum-org:service:WANCommonInterfaceConfig:1"></u:GetCommonLinkProperties>
 </s:Body>
</s:Envelope>
```
(Where you have to replace `user_ID` with the user you want to use). Additionally you need to set the header parameters: `CONTENT-TYPE=text/xml` and `SOAPACTION=urn:dslforum-org:service:WANCommonInterfaceConfig:1#GetCommonLinkProperties` (the latter depending on what function you want to call, see the XML of the `SCPDURL` of the service you want to use). You should get something back like:
```
<?xml version="1.0"?>
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" s:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
<s:Header>
<h:Challenge xmlns:h="http://soap-authentication.org/digest/2001/10/" s:mustUnderstand="1">
<Status>Unauthenticated</Status>
<Nonce>597F3C98597A26CC</Nonce>
<Realm>F!Box SOAP-Auth</Realm>
</h:Challenge>
</s:Header>
<s:Body>
<s:Fault>
<faultcode>s:Client</faultcode>
<faultstring>UPnPError</faultstring>
<detail>
<UPnPError xmlns="urn:dslforum-org:control-1-0">
<errorCode>503</errorCode>
<errorDescription>Auth. failed</errorDescription>
</UPnPError>
</detail>
</s:Fault>
</s:Body>
</s:Envelope>
```

![image](https://user-images.githubusercontent.com/10585956/223795126-18a7172f-2ca3-44fc-84d4-4492b50d2b3b.png)


Now you take the Nonce and Realm from it. If you trust me enough, you can generate the required auth codes with [aypac.de/tr064_nonce.php?realm=F!Box%20SOAP-Auth&uid=user_ID&pw=superS3cret!&sn=597F3C98597A26CC](http://aypac.de/tr064_nonce.php?realm=F!Box%20SOAP-Auth&uid=user_ID&pw=superS3cret!&sn=597F3C98597A26CC). - just replace the four fields in the URL accordingly (_if you don't trust me enough you can change passwords before and after using this tool or implement your own according to the documentation_). Now, you need to do the same request again, but now with this body (where you need to make sure to use the same `<Nonce>`, `<Realm>`, `<UserID>`, and the code from the last line of that website in the `<Auth>` tag):
```
<?xml version="1.0"?>
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" s:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
 <s:Header>
  <h:ClientAuth xmlns:h="http://soap-authentication.org/digest/2001/10/" s:mustUnderstand="1">
   <Nonce>597F3C98597A26CC</Nonce>
   <Auth>873bebf0f89304fb8be7dda810ece682</Auth>
   <UserID>user_ID</UserID>
   <Realm>F!Box SOAP-Auth</Realm>
  </h:ClientAuth>
 </s:Header>
 <s:Body>
  <u:GetCommonLinkProperties xmlns:u="urn:dslforum-org:service:WANCommonInterfaceConfig:1"></u:GetCommonLinkProperties>
 </s:Body>
</s:Envelope>
```

where you need to replace the nonce with the one from the previous request, the auth code from the link above, and again your user ID.

Once you get a `<Status>Authenticated</Status>` you should also get values back in the body, e.g. like this:
```
<?xml version="1.0"?>
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" s:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
<s:Header>
<h:NextChallenge xmlns:h="http://soap-authentication.org/digest/2001/10/" s:mustUnderstand="1">
<Status>Authenticated</Status>
<Nonce>D7D18F2AC4DF3F9D</Nonce>
<Realm>F!Box SOAP-Auth</Realm>
</h:NextChallenge>
</s:Header>
<s:Body>
<u:GetCommonLinkPropertiesResponse xmlns:u="urn:dslforum-org:service:WANCommonInterfaceConfig:1">
<NewWANAccessType>Ethernet</NewWANAccessType>
<NewLayer1UpstreamMaxBitRate>30000</NewLayer1UpstreamMaxBitRate>
<NewLayer1DownstreamMaxBitRate>100000</NewLayer1DownstreamMaxBitRate>
<NewPhysicalLinkStatus>Up</NewPhysicalLinkStatus>
</u:GetCommonLinkPropertiesResponse>
</s:Body>
</s:Envelope>
```
Voilà, here are the values we were requesting (e.g. `NewLayer1UpstreamMaxBitRate`).

For the next request you need to use this new nonce (here `D7D18F2AC4DF3F9D`) and generate a new Auth code.