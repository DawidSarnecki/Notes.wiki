### Authorization Code Flow

**Imoprtant:[ OAuth 2.0 is not an authentication protocol.](https://oauth.net/articles/authentication/)**

Members:
* client
* resource owner
* authorization server  

Flow
1. Client request with params: response_type, scope, clinet_id, redirect_uri
1. Response with generated acess code
1. Request for token
1. Response with generated token
1. Requset for data to server.

### Choosing method for getting the token
* Implicit Grant - client in web browser
* Client credentials flow - for business partners
* Authorization Code Flow - client is a reseurce owner using trusted 3-party app
* Resurce Owner Credentials - please discuss about project basis. 

### Threats
* no secured communication cannal -> hardening
* autorization server
* client

Problmes using webview with mobile apps:
* many cookies
* no isolation
* step behind - a lock sign on adres bar  

Solutions:
* Custom Tabs
* own URI
* PKC

_source: Marcin Piosek, Oauth jak działa i co może pójść nie tak, Programista  10/2016_