# Minion Registration

### Overview
When a new minion is brought online, it has to register with the server first if it's missing credentials.This is accomplish through the API.

The minion will need a [registration key](https://github.com/DynasticHQ/paranoid-api/wiki/Glossary#registration-key) that is created during server setup. This registration key is used only once for registering the minion with the server. It's the [HMAC](https://en.wikipedia.org/wiki/Hash-based_message_authentication_code) secret used to sign the HTTP request.

If the registration process is validated, the API request will return a unique [minion key](https://github.com/DynasticHQ/paranoid-api/wiki/Glossary#minion-key). This is a secret key unique to each minion that will be used for any future API requests.


### Details 
TODO
