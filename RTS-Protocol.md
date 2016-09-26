#RTS Protocol
RTS endpoints are build on top o WebSockets and JSON formatted messages. 
* **id** 
* **clt**
* **typ** (pub, snd, rpl)
* **cmd** (ok, obs, cpl, err)
* **path**
* **headers**
* **args**
* **res**

##Network models
(basic sync/async)

![Basic Request/Response](https://github.com/shumy/remote-entity/wiki/images/base.sd.png)

(reactive)

![Reactive Request/Response](https://github.com/shumy/remote-entity/wiki/images/reactive.sd.png)