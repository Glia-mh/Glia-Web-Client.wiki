<h1> Pubnub Overview </h1> 

<p> Pubnub is a service that easily allows apps to transfer data via sockets, in real time. It works on a subscribe / publish model, i.e. Apps can subscribe to what are known as channels, and publish messages on those channels, which all clients subscribed to a given channel can then receive </p>

<h4> Note, official documentation: https://www.pubnub.com/docs/react-native-javascript/pubnub-javascript-sdk </h4>

<p> Pubnub is only used to connect between clients. The database does not interact with pubnub in any way whatsoever. Pubnub is only used for the chat functionality. 

To organize the channels, each of them is labeled sequentially, as Conversation 1, Conversation 2, .... Conversation N, and so on. Each channel corresponds to one chat, which has one counselor and 4 people. 