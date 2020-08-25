# Introduction to Nano WebSockets
The Nano WebSocket API provides real-time access to network events and node functions, allowing your application to receive new information as soon as the node sees or processes the data.

For further information and guidance, visit the [Nano documentation website at docs.nano.org](https://docs.nano.org/integration-guides/websockets/).

## Node configuration
In order to utilise the WebSockets functionality, you will need to configure and enable them in the settings. These can be found in the `config-node.toml` configuration file:
- `node.websocket/enable` must be set to `true`
- `node.websocket/address` should be set to `::1` in most instances, unless you need to bind the socket to a different port
- `node.websocket/port` is the port the websocket should listen on — by default, this value is 7078

# How to use the library
The [NanoWebSocketClient](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/NanoWebSocketClient.html) class is the primary class used to configure and connect to the node's WebSocket interface. The constructor argument takes the address and port of the websocket endpoint, or will default to `localhost:7078` if using the parameter-less variant.

In order to use the WebSocket library, it is recommended that you first specify a `SocketListener` object to monitor the status of the WebSocket. This can be accomplished through the `setSocketListener(SocketListener)` method within the NanoWebSocketClient class, and will allow you to be notified of when the websocket is opened and closed, as well as dealing with uncaught exceptions which may occur.

Once the above is done, a listener should be registered for each topic you want to listen to. While the order of this step isn't a necessity and can be done while the WebSocket is open, it's best to register your observers before to ensure no information is missed or lost. To do this, call any of the relevant `getTopicXXX().registerListener(TopicListener)` methods.

You can now initiate the Websocket connection through the use of the `connect()` method. This will attempt to connect to the node's WebSocket, or return false if the connection could not be established.

Finally, you will need to subscribe to any of the topics through the `subscribe()` method. Some topics may support additional parameters, options and filters which you can pass through this method (check the table below), and others may also provide an update function for modifying existing filters. Calling the method without a timeout value will process them asynchronously, while the timeout variants (even with an indefinite timeout) will block and wait for an acknowledgement response from the server.

## Supported topics

Topic | Method | Class | Message class | Options class | Updates class
--- | --- | --- | --- | --- | ---
`confirmation` | [getTopicConfirmedBlocks()](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/NanoWebSocketClient.html#getTopicConfirmedBlocks--) | [WsTopicConfirmation](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/WsTopicConfirmation.html) | [TopicMessageConfirmation](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/message/TopicMessageConfirmation.html) | [TopicOptionsConfirmation](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/options/TopicOptionsConfirmation.html) | [TopicUpdateConfirmation](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/options/TopicUpdateConfirmation.html)
`active_difficulty` | [getTopicActiveDifficulty()](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/NanoWebSocketClient.html#getTopicConfirmedBlocks--) | [WsTopicActiveDifficulty](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/WsTopicActiveDifficulty.html) | [TopicMessageActiveDifficulty](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/message/TopicMessageActiveDifficulty.html) | N/A | N/A
`bootstrap` | [getTopicBootstrap()](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/NanoWebSocketClient.html#getTopicBootstrap--) | [WsTopicBootstrap](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/WsTopicBootstrap.html) | [TopicMessageBootstrap](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/message/TopicMessageBootstrap.html) | N/A | N/A
`stopped_election` | [getTopicStoppedElection()](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/NanoWebSocketClient.html#getTopicStoppedElection--) | [WsTopicStoppedElection](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/WsTopicStoppedElection.html) | [TopicMessageStoppedElection](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/message/TopicMessageStoppedElection.html) | N/A | N/A
`telemetry` | [getTopicTelemetry()](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/NanoWebSocketClient.html#getTopicTelemetry--) | [WsTopicTelemetry](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/WsTopicTelemetry.html) | [TopicMessageTelemetry](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/message/TopicMessageTelemetry.html) | N/A | N/A
`new_unconfirmed_block` | [getTopicUnconfirmedBlocks()](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/NanoWebSocketClient.html#getTopicUnconfirmedBlocks--) | [WsTopicUnconfirmedBlocks](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/WsTopicUnconfirmedBlocks.html) | [TopicMessageUnconfirmedBlock](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/message/TopicMessageUnconfirmedBlock.html) | N/A | N/A
`vote` | [getTopicVote()](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/NanoWebSocketClient.html#getTopicVote--) | [WsTopicVote](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/WsTopicVote.html) | [TopicMessageVote](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/message/TopicMessageVote.html) | [TopicOptionsVote](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/options/TopicOptionsVote.html) | N/A
`work` | [getTopicWork()](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/NanoWebSocketClient.html#getTopicWork--) | [WsTopicWork](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/WsTopicWork.html) | [TopicMessageWork](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/websocket/topic/message/TopicMessageWork.html) | N/A | N/A

## Example
In the example below, we will 
```java
// Create a WebSocket client, with an endpoint address of localhost:7078 (the default address)
NanoWebSocketClient ws = new NanoWebSocketClient();

// Register a listener

-- TODO --
```