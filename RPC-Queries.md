# Introduction to RPC requests
A query request is simply a command which can be sent to the official Nano node through RPC commands. Requests can be used for changing the state of a node or it's configured wallets, or for obtaining information from it about its current status or retrieving the block details from the ledger.

Requests are first serialized into the relevant JSON syntax and then sent over the HTTP protocol to the specified node address and port. From here the node will execute the command and feedback any necessary information as a response, which is then deserialized into the appropriate class.

***Note: If you're using an external or public RPC service, consider reading the [section on third-party services](#third-party-rpc-providers).***

## Node configuration
View [the official Nano documentation](https://docs.nano.org/running-a-node/configuration/) for further detailed information on node configuration.

In order to make RPC requests, the external node needs to be correctly configured to accept and listen for them. To do this, you will need to open the following configuration files in the node's local working directory:
- `config-node.toml`:
  - `rpc.enable` must be set to `true` in order for the node to accept RPC commands
- `config-rpc.toml`:
  - `address` should be set to the network the RPC sever should bind to — for local connections, use `::1`
  - `port` is the port which the RPC server binds to — default is `7076`
  - `enable_control` needs to be set to `true` if you wish to use the control commands

# How to use the library
Use the [RpcQueryNode](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/RpcQueryNode.html) class to specify a remote node which accepts RPC requests and handles all requests. Each instance represents a different node endpoint (ip/port), allowing your program to operate with multiple nodes if necessary. **If an IP address and port are not specified, then the library will default to using localhost on port 7076.**

To specify a request and parameters, use one of the available pre-defined classes listed in the lookup table at the bottom of this page, or create your own for unsupported operations or custom nodes.

## Examples
### Synchronous queries (blocking)
Interacting with the node, the ledger and its wallets is a relatively simple process.
The following sample sends a request to the node to create a new account from a given seed and index.

```java
try {
    // Configure a connection to localhost:7076
    RpcQueryNode rpc = new RpcQueryNode();
    
    // Construct the request and arguments
    RequestBlockInfo req = new RequestBlockInfo(
            "B3B23FD0AB8B6E440953D443402EEE14BC7A3A1E3F71D60C43D001587EAD80F7");
    
    // Process the query
    ResponseBlockInfo info = rpc.processRequest(req);
        
    // Handle/print retrieved information
    System.out.println("Amount: " + info.getAmount());
    System.out.println("Type: " + info.getContents().getType());
    System.out.println("Height: " + info.getHeight());
} catch (RpcException | IOException e) {
    e.printStackTrace();
}
```

This outputs the following text to the console:

```text
Amount: 15.628446… Nano
Type: state
Height: 525576
```

### Asynchronous queries (non-blocking callbacks)
You can also make asynchronous requests to the node, which will prevent the called thread from locking up by utilizing a thread pool and callbacks.
The following example code queries the balance of the specified account, and prints it to the console:

```java
// Configure a connection to localhost:7076
RpcQueryNode rpc = new RpcQueryNode();

// Construct the request and arguments
RequestAccountBalance req = new RequestAccountBalance(
        "nano_3x4ui45q1cw8hydmfdn4ec5ijsdqi4ryp14g4ayh71jcdkwmddrq7ca9xzn9");

// Process the request and define callback as anonymous class
rpc.processRequestAsync(req, new QueryCallback<>() {
    @Override
    public void onResponse(ResponseBalance response, RequestAccountBalance request) {
        // Print the balance
        System.out.println("Account balance: " + response.getTotal());
    }
    
    @Override
    public void onFailure(RpcException ex, RequestAccountBalance request) {
        ex.printStackTrace();
    }
    
    @Override
    public void onFailure(IOException ex, RequestAccountBalance request) {
        ex.printStackTrace();
    }
});
```

This gives the following response output in the console:

```text
Account balance: 12,888,717.767914… Nano
```

You can also retrieve a `Future` object from the call, like so:
```java
Future<ResponseVersion> versionRes = node.processRequestAsync(new RequestVersion());

// ... elsewhere in your program ...
if (versionRes.isDone()) {
    ResponseVersion ver = versionRes.get();
    System.out.println("Node version: " + ver.getNodeVendor());
}
```

## Third-party RPC providers
A range of pre-defined public RPC providers are available in the [`RpcServiceProviders`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/util/RpcServiceProviders.html) class through static methods. These offer additional parsing of their own special exception messages and allow you to easily provide any API keys.

If you want to perform wallet-related actions when using an untrusted or unsafe RPC service, you should consider using the [`LocalRpcWalletAccount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/util/wallet/LocalRpcWalletAccount.html) class. This allows you to send and receive funds *without exposing the private key* to the node, as all blocks are created and signed locally. Consider the example code below:

```java
RpcQueryNode rpcClient = RpcServiceProviders.nanex(); // Use nanex.cc public RPC API

// Construct a block producer object with your configuration
BlockProducer blockProducer = new StateBlockProducer(
        BlockProducerSpecification.builder()
                .defaultRepresentative("nano_3caprkc56ebsaakn4j4n7g9p8h358mycfjcyzkrfw1nai6prbyk8ihc5yjjk")
                .workGenerator(new NodeWorkGenerator(rpcClient)) // Generate work on the node
                .build()
);

// Create account from private key
LocalRpcWalletAccount account = new LocalRpcWalletAccount(
        new HexData("183A1DEDCA9CD37029456C8A2ED31460A0E9A8D18032676010AC11B02A442417"), // Private key
        rpcClient, blockProducer); // Using the RPC client and BlockProducer defined above

// Print account info
System.out.printf("Using account address %s%n", account.getAccount());
System.out.printf("Initial balance: %s%n", account.getBalance());

// Receive all pending funds
System.out.printf("Received %,d blocks%n", account.receiveAll().size());
System.out.printf("Balance: %s%n", account.getBalance());

// Send funds to another account
System.out.printf("Send block hash: %s%n", account.send(
        NanoAccount.parseAddress("nano_34qjpc8t1u6wnb584pc4iwsukwa8jhrobpx4oea5gbaitnqafm6qsgoacpiz"),
        NanoAmount.valueOfNano("0.01"))
        .getHash());
```

## Exceptions table
The below table contains a list of supported RPC exceptions that are automatically parsed and thrown. While these can be helpful, the actual exception class thrown should not be relied upon for any critical components of your program due to inconsistencies in the error response from the node. In cases where the appropriate exception category cannot be parsed, an `RpcUnrecognizedException` will be thrown.

Exception class | Description
| --- | --- |
[`RpcException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcException.html)<br><sup>*Base exception class*</sup> | The default superclass RPC exception, thrown if there is an error with the query or node.
[`RpcExternalException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcExternalException.html) | Base exception for errors returned by the node.
[`RpcInvalidArgumentException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcInvalidArgumentException.html) | Thrown if one of the given request arguments are not valid.
[`RpcEntityNotFoundException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcEntityNotFoundException.html) | Thrown if one of the referenced entities (eg. account, wallet, block hash) do not exist.
[`RpcWalletLockedException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcWalletLockedException.html) | Thrown when a query needs access to a wallet which is currently locked.
[`RpcConfigForbiddenException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcConfigForbiddenException.html) | Thrown if a requested command is disallowed due to a configuration option on the node.<br>*You will need to change the relevant settings in the node's configuration.*
[`RpcFeatureDisabledException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcFeatureDisabledException.html)<br><sup>*Extends `RpcConfigForbiddenException`*</sup> | Thrown if a requested command requires a feature which is disabled on the node.<br>*You will need to change the relevant settings in the node's configuration.*
[`RpcControlDisabledException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcControlDisabledException.html)<br><sup>*Extends `RpcFeatureDisabledException`*</sup> | Thrown when a request needs control access (which isn't enabled on the node).<br>*Refer to configuration section above to change this.*
[`RpcCommandNotAllowedException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcCommandNotAllowedException.html)<br><sup>*Extends `RpcFeatureDisabledException`*</sup> | Thrown when a request command is blocked.<br>*These could be unsafe commands available only on the beta network, or blocked commands from a third-party node gateway.*
[`RpcRequestCancelledException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcRequestCancelledException.html) | Thrown if a request was cancelled before it could be completed (eg. work generation request through `work_cancel`).
[`RpcInvalidRequestJsonException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcInvalidRequestJsonException.html) | Thrown if the node was unable to parse the sent request.<br/>*Ensure you are using the right version of jNano for the node version you are using.*
[`RpcUnknownCommandException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcUnknownCommandException.html) | Thrown if the node does not understand the request command.<br/>*Ensure you are using the right version of jNano for the node version you are using.*
[`RpcInternalException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcInternalException.html) | Thrown if the node encounters an internal error.
[`RpcUnrecognizedException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcUnrecognizedException.html) | Thrown if the underlying exception type, category or details could not be determined.
[`RpcInvalidResponseException`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/exception/RpcInvalidResponseException.html) | Thrown if the node returns an invalid JSON response.<br/>*Ensure you are using the right version of jNano for the node version you are using.*

## Command lookup table
Below is a list of request and response commands currently supported by jNano. Request classes are located in the `uk.oczadly.karl.jnano.rpc.request.{category}` packages, and response classes are in the `uk.oczadly.karl.jnano.rpc.response` package.

For more information on commands, view the [official Nano RPC documentation](https://docs.nano.org/commands/rpc-protocol/).

RPC command | Request class | Response class
| --- | --- | --- |
[`account_balance`](https://docs.nano.org/commands/rpc-protocol/#account_balance) | [`RequestAccountBalance`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestAccountBalance.html) | [`ResponseBalance`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBalance.html)
[`account_block_count`](https://docs.nano.org/commands/rpc-protocol/#account_block_count) | [`RequestAccountBlockCount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestAccountBlockCount.html) | [`ResponseAccountBlockCount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccountBlockCount.html)
[`account_get`](https://docs.nano.org/commands/rpc-protocol/#account_get) | [`RequestAccountFromKey`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestAccountFromKey.html) | [`ResponseAccount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccount.html)
[`account_history`](https://docs.nano.org/commands/rpc-protocol/#account_history) | [`RequestAccountHistory`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestAccountHistory.html) | [`ResponseAccountHistory`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccountHistory.html)
[`account_info`](https://docs.nano.org/commands/rpc-protocol/#account_info) | [`RequestAccountInfo`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestAccountInfo.html) | [`ResponseAccountInfo`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccountInfo.html)
[`account_key`](https://docs.nano.org/commands/rpc-protocol/#account_key) | [`RequestAccountPublicKey`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestAccountPublicKey.html) | [`ResponseKey`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseKey.html)
[`account_representative`](https://docs.nano.org/commands/rpc-protocol/#account_representative) | [`RequestAccountRepresentative`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestAccountRepresentative.html) | [`ResponseAccount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccount.html)
[`account_weight`](https://docs.nano.org/commands/rpc-protocol/#account_weight) | [`RequestAccountWeight`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestAccountWeight.html) | [`ResponseAmount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAmount.html)
[`accounts_balances`](https://docs.nano.org/commands/rpc-protocol/#accounts_balances) | [`RequestMultiAccountBalances`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestMultiAccountBalances.html) | [`ResponseMultiAccountBalances`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseMultiAccountBalances.html)
[`accounts_frontiers`](https://docs.nano.org/commands/rpc-protocol/#accounts_frontiers) | [`RequestMultiAccountFrontiers`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestMultiAccountFrontiers.html) | [`ResponseMultiAccountFrontiers`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseMultiAccountFrontiers.html)
[`accounts_pending`](https://docs.nano.org/commands/rpc-protocol/#accounts_pending) | [`RequestMultiAccountsPending`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestMultiAccountsPending.html) | [`ResponseMultiAccountsPending`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseMultiAccountsPending.html)
[`active_difficulty`](https://docs.nano.org/commands/rpc-protocol/#active_difficulty) | [`RequestActiveDifficulty`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestActiveDifficulty.html) | [`ResponseActiveDifficulty`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseActiveDifficulty.html)
[`available_supply`](https://docs.nano.org/commands/rpc-protocol/#available_supply) | [`RequestAvailableSupply`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestAvailableSupply.html) | [`ResponseAmount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAmount.html)
[`block_account`](https://docs.nano.org/commands/rpc-protocol/#block_account) | [`RequestBlockAccount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBlockAccount.html) | [`ResponseAccount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccount.html)
[`block_confirm`](https://docs.nano.org/commands/rpc-protocol/#block_confirm) | [`RequestBlockConfirm`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBlockConfirm.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`block_count`](https://docs.nano.org/commands/rpc-protocol/#block_count) | [`RequestBlockCount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBlockCount.html) | [`ResponseBlockCount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockCount.html)
[`block_count_type`](https://docs.nano.org/commands/rpc-protocol/#block_count_type) | [`RequestBlockCountByType`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBlockCountByType.html) | [`ResponseBlockCountByType`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockCountByType.html)
[`block_create`](https://docs.nano.org/commands/rpc-protocol/#block_create) | [`RequestBlockCreate`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBlockCreate.html) | [`ResponseBlockCreate`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockCreate.html)
[`block_hash`](https://docs.nano.org/commands/rpc-protocol/#block_hash) | [`RequestBlockHash`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBlockHash.html) | [`ResponseBlockHash`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockHash.html)
[`block_info`](https://docs.nano.org/commands/rpc-protocol/#block_info) | [`RequestBlockInfo`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBlockInfo.html) | [`ResponseBlockInfo`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockInfo.html)
[`blocks`](https://docs.nano.org/commands/rpc-protocol/#blocks) | [`RequestMultiBlocks`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestMultiBlocks.html) | [`ResponseBlocksMap`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlocksMap.html)
[`blocks_info`](https://docs.nano.org/commands/rpc-protocol/#blocks_info) | [`RequestMultiBlocksInfo`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestMultiBlocksInfo.html) | [`ResponseMultiBlockInfo`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseMultiBlockInfo.html)
[`bootstrap`](https://docs.nano.org/commands/rpc-protocol/#bootstrap) | [`RequestBootstrap`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBootstrap.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`bootstrap_lazy`](https://docs.nano.org/commands/rpc-protocol/#bootstrap_lazy) | [`RequestBootstrapLazy`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBootstrapLazy.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`bootstrap_any`](https://docs.nano.org/commands/rpc-protocol/#bootstrap_any) | [`RequestBootstrapAny`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBootstrapAny.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`chain`](https://docs.nano.org/commands/rpc-protocol/#chain) | [`RequestChain`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestChain.html) | [`ResponseBlockHashes`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockHashes.html)
[`confirmation_active`](https://docs.nano.org/commands/rpc-protocol/#confirmation_active) | [`RequestConfirmationActive`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestConfirmationActive.html) | [`ResponseBlockConfirmations`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockConfirmations.html)
[`confirmation_info`](https://docs.nano.org/commands/rpc-protocol/#confirmation_info) | [`RequestConfirmationInfo`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestConfirmationInfo.html) | [`ResponseConfirmationInfo`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseConfirmationInfo.html)
[`confirmation_quorum`](https://docs.nano.org/commands/rpc-protocol/#confirmation_quorum) | [`RequestConfirmationQuorum`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestConfirmationQuorum.html) | [`ResponseConfirmationQuorum`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseConfirmationQuorum.html)
[`delegators`](https://docs.nano.org/commands/rpc-protocol/#delegators) | [`RequestDelegators`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestDelegators.html) | [`ResponseDelegators`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseDelegators.html)
[`delegators_count`](https://docs.nano.org/commands/rpc-protocol/#delegators_count) | [`RequestDelegatorsCount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestDelegatorsCount.html) | [`ResponseCount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseCount.html)
[`deterministic_key`](https://docs.nano.org/commands/rpc-protocol/#deterministic_key) | [`RequestDeterministicKey`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestDeterministicKey.html) | [`ResponseKeyPair`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseKeyPair.html)
[`frontier_count`](https://docs.nano.org/commands/rpc-protocol/#frontier_count) | [`RequestFrontierCount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestFrontierCount.html) | [`ResponseCount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseCount.html)
[`frontiers`](https://docs.nano.org/commands/rpc-protocol/#frontiers) | [`RequestFrontiers`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestFrontiers.html) | [`ResponseMultiAccountFrontiers`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseMultiAccountFrontiers.html)
[`keepalive`](https://docs.nano.org/commands/rpc-protocol/#keepalive) | [`RequestKeepAlive`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestKeepAlive.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`key_create`](https://docs.nano.org/commands/rpc-protocol/#key_create) | [`RequestKeyCreate`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestKeyCreate.html) | [`ResponseKeyPair`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseKeyPair.html)
[`key_expand`](https://docs.nano.org/commands/rpc-protocol/#key_expand) | [`RequestKeyExpand`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestKeyExpand.html) | [`ResponseKeyPair`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseKeyPair.html)
[`ledger`](https://docs.nano.org/commands/rpc-protocol/#ledger) | [`RequestLedger`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestLedger.html) | [`ResponseLedger`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseLedger.html)
[`peers`](https://docs.nano.org/commands/rpc-protocol/#peers) | [`RequestPeers`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestPeers.html) | [`ResponsePeers`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponsePeers.html)
[`pending`](https://docs.nano.org/commands/rpc-protocol/#pending) | [`RequestPending`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestPending.html) | [`ResponsePending`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponsePending.html)
[`pending_exists`](https://docs.nano.org/commands/rpc-protocol/#pending_exists) | [`RequestPendingExists`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestPendingExists.html) | [`ResponseExists`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseExists.html)
[`process`](https://docs.nano.org/commands/rpc-protocol/#process) | [`RequestProcess`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestProcess.html) | [`ResponseBlockHash`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockHash.html)
[`representatives`](https://docs.nano.org/commands/rpc-protocol/#representatives) | [`RequestRepresentatives`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestRepresentatives.html) | [`ResponseRepresentatives`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseRepresentatives.html)
[`representatives_online`](https://docs.nano.org/commands/rpc-protocol/#representatives_online) | [`RequestRepresentativesOnline`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestRepresentativesOnline.html) | [`ResponseOnlineRepresentatives`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseOnlineRepresentatives.html)
[`republish`](https://docs.nano.org/commands/rpc-protocol/#republish) | [`RequestRepublish`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestRepublish.html) | [`ResponseBlockHashes`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockHashes.html)
[`sign`](https://docs.nano.org/commands/rpc-protocol/#sign) | [`RequestSign`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestSign.html) | [`ResponseSignature`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSignature.html)
[`stop`](https://docs.nano.org/commands/rpc-protocol/#stop) | [`RequestStop`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestStop.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`successors`](https://docs.nano.org/commands/rpc-protocol/#successors) | [`RequestSuccessors`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestSuccessors.html) | [`ResponseBlockHashes`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockHashes.html)
[`telemetry`](https://docs.nano.org/commands/rpc-protocol/#telemetry) | [`RequestTelemetry`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestTelemetry.html) | [`ResponseTelemetry`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseTelemetry.html) |
[`validate_account_number`](https://docs.nano.org/commands/rpc-protocol/#validate_account_number) | [`RequestValidateAccount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestValidateAccount.html) | [`ResponseValidation`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseValidation.html)
[`version`](https://docs.nano.org/commands/rpc-protocol/#version) | [`RequestVersion`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestVersion.html) | [`ResponseVersion`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseVersion.html)
[`unchecked`](https://docs.nano.org/commands/rpc-protocol/#unchecked) | [`RequestUnchecked`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestUnchecked.html) | [`ResponseBlocksMap`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlocksMap.html)
[`unchecked_clear`](https://docs.nano.org/commands/rpc-protocol/#unchecked_clear) | [`RequestUncheckedClear`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestUncheckedClear.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`unchecked_get`](https://docs.nano.org/commands/rpc-protocol/#unchecked_get) | [`RequestUncheckedGet`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestUncheckedGet.html) | [`ResponseBlock`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlock.html)
[`unchecked_keys`](https://docs.nano.org/commands/rpc-protocol/#unchecked_keys) | [`RequestUncheckedKeys`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestUncheckedKeys.html) | [`ResponseUncheckedKeys`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseUncheckedKeys.html)
[`unopened`](https://docs.nano.org/commands/rpc-protocol/#unopened) | [`RequestUnopened`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestUnopened.html) | [`ResponseUnopened`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseUnopened.html)
[`uptime`](https://docs.nano.org/commands/rpc-protocol/#uptime) | [`RequestUptime`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestUptime.html) | [`ResponseUptime`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseUptime.html)
[`work_cancel`](https://docs.nano.org/commands/rpc-protocol/#work_cancel) | [`RequestWorkCancel`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestWorkCancel.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`work_generate`](https://docs.nano.org/commands/rpc-protocol/#work_generate) | [`RequestWorkGenerate`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestWorkGenerate.html) | [`ResponseWork`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWork.html)
[`work_peer_add`](https://docs.nano.org/commands/rpc-protocol/#work_peer_add) | [`RequestWorkPeerAdd`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestWorkPeerAdd.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`work_peers`](https://docs.nano.org/commands/rpc-protocol/#work_peers) | [`RequestWorkPeers`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestWorkPeers.html) | [`ResponseWorkPeers`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWorkPeers.html)
[`work_peers_clear`](https://docs.nano.org/commands/rpc-protocol/#work_peers_clear) | [`RequestWorkPeersClear`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestWorkPeersClear.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`work_validate`](https://docs.nano.org/commands/rpc-protocol/#work_validate) | [`RequestWorkValidate`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestWorkValidate.html) | [`ResponseWorkValidation`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWorkValidation.html)
[`account_create`](https://docs.nano.org/commands/rpc-protocol/#account_create) | [`RequestAccountCreate`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestAccountCreate.html) | [`ResponseAccount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccount.html)
[`account_list`](https://docs.nano.org/commands/rpc-protocol/#account_list) | [`RequestAccountList`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestAccountList.html) | [`ResponseAccounts`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccounts.html)
[`account_move`](https://docs.nano.org/commands/rpc-protocol/#account_move) | [`RequestAccountsMove`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestAccountsMove.html) | [`ResponseAccountsMoved`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccountsMoved.html)
[`account_remove`](https://docs.nano.org/commands/rpc-protocol/#account_remove) | [`RequestAccountRemove`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestAccountRemove.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`account_representative_set`](https://docs.nano.org/commands/rpc-protocol/#account_representative_set) | [`RequestAccountRepresentativeSet`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestAccountRepresentativeSet.html) | [`ResponseBlockHash`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockHash.html)
[`accounts_create`](https://docs.nano.org/commands/rpc-protocol/#accounts_create) | [`RequestAccountsCreate`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestAccountsCreate.html) | [`ResponseAccounts`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccounts.html)
[`password_change`](https://docs.nano.org/commands/rpc-protocol/#password_change) | [`RequestPasswordChange`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestPasswordChange.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`password_enter`](https://docs.nano.org/commands/rpc-protocol/#password_enter) | [`RequestPasswordEnter`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestPasswordEnter.html) | [`ResponseValidation`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseValidation.html)
[`password_valid`](https://docs.nano.org/commands/rpc-protocol/#password_valid) | [`RequestPasswordValid`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestPasswordValid.html) | [`ResponseValidation`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseValidation.html)
[`receive`](https://docs.nano.org/commands/rpc-protocol/#receive) | [`RequestReceive`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestReceive.html) | [`ResponseBlockHash`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockHash.html)
[`receive_minimum`](https://docs.nano.org/commands/rpc-protocol/#receive_minimum) | [`RequestReceiveMinimum`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestReceiveMinimum.html) | [`ResponseAmount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAmount.html)
[`receive_minimum_set`](https://docs.nano.org/commands/rpc-protocol/#receive_minimum_set) | [`RequestReceiveMinimumSet`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestReceiveMinimumSet.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`search_pending`](https://docs.nano.org/commands/rpc-protocol/#search_pending) | [`RequestSearchPending`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestSearchPending.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`search_pending_all`](https://docs.nano.org/commands/rpc-protocol/#search_pending_all) | [`RequestSearchPendingAll`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestSearchPendingAll.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`send`](https://docs.nano.org/commands/rpc-protocol/#send) | [`RequestSend`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestSend.html) | [`ResponseBlockHash`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockHash.html)
[`wallet_add`](https://docs.nano.org/commands/rpc-protocol/#wallet_add) | [`RequestWalletAdd`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletAdd.html) | [`ResponseAccount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccount.html)
[`wallet_add_watch`](https://docs.nano.org/commands/rpc-protocol/#wallet_add_watch) | [`RequestWalletAddWatch`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletAddWatch.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`wallet_balances`](https://docs.nano.org/commands/rpc-protocol/#wallet_balances) | [`RequestWalletBalances`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletBalances.html) | [`ResponseMultiAccountBalances`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseMultiAccountBalances.html)
[`wallet_change_seed`](https://docs.nano.org/commands/rpc-protocol/#wallet_change_seed) | [`RequestWalletChangeSeed`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletChangeSeed.html) | [`ResponseWalletChangeSeed`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWalletChangeSeed.html)
[`wallet_contains`](https://docs.nano.org/commands/rpc-protocol/#wallet_contains) | [`RequestWalletContains`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletContains.html) | [`ResponseExists`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseExists.html)
[`wallet_create`](https://docs.nano.org/commands/rpc-protocol/#wallet_create) | [`RequestWalletCreate`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletCreate.html) | [`ResponseWalletId`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWalletId.html)
[`wallet_destroy`](https://docs.nano.org/commands/rpc-protocol/#wallet_destroy) | [`RequestWalletDestroy`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletDestroy.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`wallet_export`](https://docs.nano.org/commands/rpc-protocol/#wallet_export) | [`RequestWalletExport`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletExport.html) | [`ResponseWalletExport`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWalletExport.html)
[`wallet_frontiers`](https://docs.nano.org/commands/rpc-protocol/#wallet_frontiers) | [`RequestWalletFrontiers`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletFrontiers.html) | [`ResponseMultiAccountFrontiers`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseMultiAccountFrontiers.html)
[`wallet_history`](https://docs.nano.org/commands/rpc-protocol/#wallet_history) | [`RequestWalletHistory`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletHistory.html) | [`ResponseWalletHistory`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWalletHistory.html)
[`wallet_info`](https://docs.nano.org/commands/rpc-protocol/#wallet_info) | [`RequestWalletInfo`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletInfo.html) | [`ResponseWalletInfo`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWalletInfo.html)
[`wallet_ledger`](https://docs.nano.org/commands/rpc-protocol/#wallet_ledger) | [`RequestWalletLedger`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletLedger.html) | [`ResponseLedger`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseLedger.html)
[`wallet_lock`](https://docs.nano.org/commands/rpc-protocol/#wallet_lock) | [`RequestWalletLock`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletLock.html) | [`ResponseWalletLocked`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWalletLocked.html)
[`wallet_locked`](https://docs.nano.org/commands/rpc-protocol/#wallet_locked) | [`RequestWalletLocked`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletLocked.html) | [`ResponseWalletLocked`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWalletLocked.html)
[`wallet_pending`](https://docs.nano.org/commands/rpc-protocol/#wallet_pending) | [`RequestWalletPending`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletPending.html) | [`ResponseWalletPending`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWalletPending.html)
[`wallet_representative`](https://docs.nano.org/commands/rpc-protocol/#wallet_representative) | [`RequestWalletRepresentative`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletRepresentative.html) | [`ResponseAccount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAccount.html)
[`wallet_representative_set`](https://docs.nano.org/commands/rpc-protocol/#wallet_representative_set) | [`RequestWalletRepresentativeSet`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletRepresentativeSet.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`wallet_republish`](https://docs.nano.org/commands/rpc-protocol/#wallet_republish) | [`RequestWalletRepublish`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletRepublish.html) | [`ResponseBlockHashes`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockHashes.html)
[`wallet_work_get`](https://docs.nano.org/commands/rpc-protocol/#wallet_work_get) | [`RequestWalletWorkGet`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWalletWorkGet.html) | [`ResponseWalletWork`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWalletWork.html)
[`work_get`](https://docs.nano.org/commands/rpc-protocol/#work_get) | [`RequestWorkGet`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWorkGet.html) | [`ResponseWork`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseWork.html)
[`work_set`](https://docs.nano.org/commands/rpc-protocol/#work_set) | [`RequestWorkSet`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/wallet/RequestWorkSet.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`krai_from_raw`](https://docs.nano.org/commands/rpc-protocol/#krai_from_raw)<br>[`krai_to_raw`](https://docs.nano.org/commands/rpc-protocol/#krai_to_raw)<br>[`mrai_from_raw`](https://docs.nano.org/commands/rpc-protocol/#mrai_from_raw)<br>[`mrai_to_raw`](https://docs.nano.org/commands/rpc-protocol/#mrai_to_raw)<br>[`rai_from_raw`](https://docs.nano.org/commands/rpc-protocol/#rai_from_raw)<br>[`rai_to_raw`](https://docs.nano.org/commands/rpc-protocol/#rai_to_raw)<br> | [`RequestConvertUnits`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/conversion/RequestConvertUnits.html) | [`ResponseAmountInt`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseAmountInt.html)
[`node_id`](https://docs.nano.org/commands/rpc-protocol/#node_id) | [`RequestNodeId`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestNodeId.html) | [`ResponseNodeId`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseNodeId.html)
[`node_id_delete`](https://docs.nano.org/commands/rpc-protocol/#node_id_delete) | [`RequestNodeIdDelete`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestNodeIdDelete.html) | [`ResponseSuccessful`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseSuccessful.html)
[`confirmation_height_currently_processing`](https://docs.nano.org/commands/rpc-protocol/#confirmation_height_currently_processing) | [`RequestConfirmationHeightProcessing`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestConfirmationHeightProcessing.html) | [`ResponseBlockHash`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBlockHash.html)
[`confirmation_history`](https://docs.nano.org/commands/rpc-protocol/#confirmation_history) | [`RequestConfirmationHistory`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestConfirmationHistory.html) | [`ResponseConfirmationHistory`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseConfirmationHistory.html)
[`bootstrap_status`](https://docs.nano.org/commands/rpc-protocol/#bootstrap_status) | [`RequestBootstrapStatus`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/request/node/RequestBootstrapStatus.html) | [`ResponseBootstrapStatus`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/rpc/response/ResponseBootstrapStatus.html)