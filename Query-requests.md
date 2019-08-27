# Introduction to query requests
## What are they?
A query request is simply a command which can be sent to the official Nano node through RPC commands. Requests can be used for changing the state of a node or it's configured wallets, or for obtaining information from it about its current status or retrieving the block details from the ledger.

Requests are first serialized into the relevant JSON syntax and then sent over the HTTP protocol to the specified node address and port. From here the node will execute the command and feedback any necessary information as a response, which is then deserialized into the appropriate class.

## Node configuration
In order to make RPC requests, the external node needs to be correctly configured to accept and listen for them. To do this, you will need to open the `config.json` file in the nodes local working directory and make the following changes:

- `rpc_enable` must be set to `true` in order for the node to accept RPC commands
- `rpc/address` should be set to the network the RPC sever should bind to - for local IPv4 connections, use `::ffff:127.0.0.1`
- `rpc/port` is the port which the RPC server binds to - default is 7076
- `rpc/enable_control` needs to be set to `true` if you wish to use the control commands
- `rpc/authorization_token` value should either be empty, or match the set authorization token value in your program

# How to use the library
Use the `uk.oczadly.karl.jnano.rpc.query.RpcQueryNode` class to specify a remote node which accepts RPC requests through the available constructors. To specify and configure a request, use one of the available pre-defined classes listed in the lookup table below.

If you want to make a synchronous request (using the current thread), pass the request instance to the `processRequest` function, and the node's response will be returned as the suitable class or an RpcException will be thrown.

To make asynchronous requests (using a separate thread), pass the request instance to the `processRequestAsync` function, 
along with a QueryCallback instance for handling the response. Once the command has been processed by the remote node, the appropriate callback function will be called from the thread, where either the response or exception can be handled.

The following RPC exceptions are automatically parsed:

<table>
  <tr>
    <th>Exception class</th>
    <th>Description</th>
  </tr>

  <tr>
    <td>RpcException</td>
    <td>The default base RPC exception, thrown if there is an error with the query or node</td>
  </tr>
  <tr>
    <td>RpcInvalidArgumentException</td>
    <td>Thrown if one of the given request arguments are not valid</td>
  </tr>
  <tr>
    <td>RpcEntityNotFoundException</td>
    <td>Thrown if one of the referenced entities (eg. account, wallet, block hash) do not exist</td>
  </tr>
  <tr>
    <td>RpcWalletLockedException</td>
    <td>Thrown when a query needs access to a wallet which is locked</td>
  </tr>
  <tr>
    <td>RpcInvalidAuthTokenException</td>
    <td>Thrown when the set authorization token doesn't match the node's</td>
  </tr>
  <tr>
    <td>RpcControlDisabledException</td>
    <td>Thrown when a request needs control access but it's disabled on the node</td>
  </tr>
  <tr>
    <td>RpcInvalidRequestJsonException</td>
    <td>Thrown if the node was unable to parse the sent request - this usually indicates that the expected request content has been changed</td>
  </tr>
  <tr>
    <td>RpcInvalidResponseException</td>
    <td>Thrown if the node returns an invalid JSON response</td>
  </tr>
  <tr>
    <td>RpcUnknownCommandException</td>
    <td>Thrown if the node does not understand the request command</td>
  </tr>
  <tr>
    <td>RpcInternalException</td>
    <td>Thrown if the node encounters an internal error</td>
  </tr>
</table>

## Examples
### Synchronous queries
Interacting with the node, the ledger and its wallets is a relatively simple process.
The following sample sends a request to the node to create a new account for the specified wallet ID.

```java
try {
    //Initialize the node - defaults to 127.0.0.1:7076
    RpcQueryNode node = new RpcQueryNode();
    
    //Construct the request (and pass query arguments)
    AccountCreateRequest request = new AccountCreateRequest(
        "B4ECF585D887B590907949C41F73BB11AA0BD4FD98563CC5D810EF26FAAD948E"); //Wallet ID argument
    
    //Send request to the node synchronously and retrieve response
    AccountResponse response = node.processRequest(request);
    
    //Output new account
    System.out.println("New account: " + response.getAccountAddress());
} catch (RpcException | IOException e) {
    e.printStackTrace();
}
```

This gives the following response:

```text
New account: xrb_34qjpc8t1u6wnb584pc4iwsukwa8jhrobpx4oea5gbaitnqafm6qsgoacpiz
```

### Asynchronous queries
You can also make asynchronous requests to the node, which will prevent the called thread from locking up by utilizing a thread pool and callbacks.
The following example code queries the version of the node's software and local ledger, and prints it out to the console terminal.

```java
//Initialize the node - defaults to 127.0.0.1:7076
RpcQueryNode node = new RpcQueryNode();

//Construct the request
NodeVersionRequest request = new NodeVersionRequest();

//Create the callback method (could also construct in-line anonymous class)
QueryCallback<NodeVersionResponse> callback = new CallbackExample();

//Send the request to the node (asynchronously)
node.processRequestAsync(request, callback);
```

```java
class CallbackExample implements QueryCallback<NodeVersionResponse> {
    
    @Override
    public void onResponse(NodeVersionResponse response) { //Called if the response is successful
        System.out.println("Node version: " + response.getNodeVendor()); //Print the node version
    }
    
    @Override
    public void onFailure(Exception ex) { //Called if there was an error when processing
        if(ex instanceof RpcException) { //Issue with the request or problem with node
            System.out.println("RPC exception occured: " + ex.getMessage());
        }
        e.printStackTrace();
    }

}
```

This gives the following response output in the console:

```text
Node version: RaiBlocks 10.0
```

