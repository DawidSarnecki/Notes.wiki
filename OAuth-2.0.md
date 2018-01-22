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

_source: Marcin Piosek, Oauth jak działa i co może pójść nie tak, Programista  10/2016_