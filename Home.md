# Reactive Through Services (RTS)

The RTS platform is born by a necessity of building modern reactive web user interfaces. A User Interface is considered to be "reactive" if any status change in a UI components are reflected immediately, by means of a user input or other external information. The user is always aware of the status of his data by this constant feedback. In the web environment there are many client side libraries that help in this task, on of the most known is [ReactiveX](http://reactivex.io/).
But the client UI is not the whole of the web app. When building information systems it's common to have server side services. The standard (on this time writing) is REST build on top of HTTP protocol. The problems starts here when we are trying to build reactive UI on top of non reactive REST services. A common use case for example, is requesting a background task and receive constant feedback on the ongoing process. REST services are mainly based on Pull network style. Although there are some Push style libraries available on top of HTTP, none is quite well integrated with modern reactive libraries like ReactiveX, I mean the Observable pattern.

##Squaring the Circle
There is (from an electronic jargon) impedance mismatch in the reactive UI and the required server side services. Also HTTP is not the best protocol for Push network style, there is a new kid on the block called WebSockets. However there is a lack of standardization for Push services, the brother of REST services!

