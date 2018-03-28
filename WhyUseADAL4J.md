# Why use ADAL4J?

ADAL4J (com.microsoft.aad.adal4j) enables developers of applications running on the Java virtual machine to acquire [tokens](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#security-token) in order to call secured Web APIs. These Web APIs can be the Microsoft Graph, or 3rd party Web APIs.

(((((Link here to more robust ADAL documentation)))))

### ADAL4J supports multiple application architectures

- [native client](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#native-client) (mobile/desktop applications) calling a Web API in the name of the user. Flows for acquiring tokens for native clients fall under the [confidential client flows]().
- daemons/services or [web clients](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-dev-glossary#web-client) (Web Apps/ Web APIs) calling a Web API in the name of a user, or without a user. Flows for acquiring tokens for web clients and and services fall under [public client flows](). 

