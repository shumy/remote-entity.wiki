#RTS Endpoint Models
RTS endpoints are build on top o WebSockets and JSON formatted messages. The use of [JSON-RPC](http://json-rpc.org/wiki/specification) was initial proposed for these messages, unfortunately JSON-RPC is also really bound to basic Request/Response model. The model we want to extend, needs at least a way to send provisional responses, and a correct way to identify these messages. Without too much details, RTS messages are composed of the fields:

* **id** message identification. Unique field when combined with clt.
* **clt** some form or extension of UUID for client identification.
* **typ** message type. Valid values are: **pub** (publish), **snd** (send), **rpl** (reply)
* **cmd** second message type. Valid values are: **ok** (ok reply or publication, res field has the response or published value), **err** (error reply, res field has the error value), **obs** (observable reply, res field has the uuid of the observable), **cpl** (observable complete publication, end of stream) or any other service method name.
* **path** service or component address. Refers to destination when in a request context, and to origin when in a response.
* **headers** group for other custom fields without clashing with predefined headers.
* **args** array of arguments of the invoked method.
* **res** response value when bound to a response context.

##Endpoint models
Here we refer to clients and endpoints that are build on top of network clients and servers (if based in TCP connections). These distinction is needed because RTS endpoint services are not necessarily in the network server. Services can be installed in network clients and servers, however the connection is still from client to server, avoiding network and firewall issues. Existing models are represented in the simplified sequence diagrams.

| basic  | publish | reactive | reactive + backpressure control |
| ------ | ------ | ------ | ------ |
| [[images/base.sd.png]] | [[images/publish.sd.png]] | [[images/reactive.sd.png]] | [[images/reactive_bpc.sd.png]] |

As stated before, the basic model is the one used in REST services. JSON-RPC is enlarged to the publish model, with notifications. RTS extends this with the concept of [Reactive Streams](http://www.reactive-streams.org/).