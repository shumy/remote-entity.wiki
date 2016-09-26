#RTS Protocol
RTS endpoints are build on top o WebSockets and JSON formatted messages. The use of [JSON-RPC](http://json-rpc.org/wiki/specification) was initial proposed for these messages, unfortunately JSON-RPC is also really bound to basic Request/Response model. The model we want to extend, needs at least a way to send provisional responses, and a correct way to identify these messages.

* **id** message identification. Unique field when combined with clt.
* **clt** some form or extension of UUID for client identification.
* **typ** message type. Valid values are: **pub** (publish), **snd** (send), **rpl** (reply)
* **cmd** second message type. Valid values are: **ok** (ok reply or publication, res field has the response or published value), **err** (error reply, res field has the error value), **obs** (observable reply, res field has the uuid of the observable), **cpl** (observable complete publication, end of stream) or any other service method name.
* **path** service or component address. Refers to destination when in a request context, and to origin when in a response.
* **headers** group for other custom fields without clashing with predefined headers.
* **args** array of arguments of the invoked method.
* **res** response value when bound to a response context.

##Network models
(basic sync/async)

![Basic Request/Response](https://github.com/shumy/remote-entity/wiki/images/base.sd.png)

(reactive)

![Reactive Request/Response](https://github.com/shumy/remote-entity/wiki/images/reactive.sd.png)