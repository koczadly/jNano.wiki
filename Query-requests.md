# Introduction to query requests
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
### Creating and configuring the connection
To communicate with the node, you need to create an instance of the `uk.oczadly.karl.jnano.rpc.RpcQueryNode` class, which will be used to send queries to. Each instance represents a different node endpoint (ip/port), allowing your program to operate with multiple nodes if necessary. **If an IP address and port are not specified, then the library will default to using localhost on port 7076.**

The following constructors are available:
* `new RpcQueryNode()` *(throws MalformedURLException)*
* `new RpcQueryNode(String authToken)` *(throws MalformedURLException)*
* `new RpcQueryNode(String address, int port)` *(throws MalformedURLException)*
* `new RpcQueryNode(String address, int port, String authToken)` *(throws MalformedURLException)*
* `new RpcQueryNode(URL address)`
* `new RpcQueryNode(URL address, String authToken)`

### Synchronous queries (blocking)
Interacting with the node, the ledger and its wallets is a relatively simple process.
The following sample sends a request to the node to create a new account for the specified wallet ID.

```java
try {
    // Configure a connection to localhost:7076
    RpcQueryNode node = new RpcQueryNode();
    
    // Construct the request (and pass query arguments)
    RequestAccountCreate request = new RequestAccountCreate(
        "B4ECF585D887B590907949C41F73BB11AA0BD4FD98563CC5D810EF26FAAD948E"); //Wallet ID argument
    
    // Send request to the node synchronously and retrieve response
    ResponseAccount response = node.processRequest(request);
    
    // Output new account
    System.out.println("New account: " + response.getAccountAddress());
} catch (RpcException | IOException e) {
    e.printStackTrace();
}
```

This gives the following response:

```text
New account: nano_34qjpc8t1u6wnb584pc4iwsukwa8jhrobpx4oea5gbaitnqafm6qsgoacpiz
```

### Asynchronous queries (non-blocking callbacks)
You can also make asynchronous requests to the node, which will prevent the called thread from locking up by utilizing a thread pool and callbacks.
The following example code queries the version of the node's software and local ledger, and prints it out to the console terminal.

```java
// Configure a connection to localhost:7076
RpcQueryNode node = new RpcQueryNode();

// Construct the request
RequestVersion request = new RequestVersion();

// Create the callback instance (could also define as a separate class)
QueryCallback<ResponseVersion> callback = new QueryCallback<ResponseVersion>() {
    @Override
    public void onResponse(ResponseVersion response) { // Called if the response is successful
        System.out.println("Node version: " + response.getNodeVendor()); // Print the node version
    }
    
    @Override
    public void onFailure(Exception ex) { // Called if there was an error when processing the query
        if(ex instanceof RpcException) { // Issue with the request or problem with node
            System.out.println("RPC exception occured: " + ex.getMessage());
        }
        e.printStackTrace();
    }
};

// Send the request to the node (asynchronously)
node.processRequestAsync(request, callback);
```

This gives the following response output in the console:

```text
Node version: Nano 20.0
```

## Lookup table
Below is a list of request and response commands currently supported by jNano (accurate as of v2.0.0).

Request classes are under the `uk.oczadly.karl.jnano.rpc.request.{category}.*` package, and response classes are under the `uk.oczadly.karl.jnano.rpc.response.*` package.

Native command | Request class | Response class | Notes
| --- | --- | --- | :---: |
account_balance | RequestAccountBalance | ResponseBalance | 
account_block_count | RequestAccountBlockCount | ResponseAccountBlockCount | 
account_get | RequestAccountFromKey | ResponseAccount | 
account_history | RequestAccountHistory | ResponseAccountHistory | 
account_info | RequestAccountInfo | ResponseAccountInfo | 
account_key | RequestAccountPublicKey | ResponseKey | 
account_representative | RequestAccountRepresentative | ResponseAccount | 
account_weight | RequestAccountWeight | ResponseAmount | 
accounts_balances | RequestMultiAccountBalances | ResponseMultiAccountBalances | 
accounts_frontiers | RequestMultiAccountFrontiers | ResponseMultiAccountFrontiers | 
accounts_pending | RequestMultiAccountsPending | ResponseMultiAccountsPending | 
active_difficulty | RequestActiveDifficulty | ResponseActiveDifficulty | 
available_supply | RequestAvailableSupply | ResponseAmount | 
block_account | RequestBlockAccount | ResponseAccount | 
block_confirm | RequestBlockConfirm | ResponseSuccessful | 
block_count | RequestBlockCount | ResponseBlockCount | 
block_count_type | RequestBlockCountByType | ResponseBlockCountByType | 
block_create | RequestBlockCreate | ResponseBlockCreate | 1
block_hash | RequestBlockHash | ResponseBlockHash | 
block_info | RequestBlockInfo | ResponseBlockInfo | 
blocks | RequestMultiBlocks | ResponseBlocksMap | 
blocks_info | RequestMultiBlocksInfo | ResponseMultiBlockInfo | 
bootstrap | RequestBootstrap | ResponseSuccessful | 
bootstrap_any | RequestBootstrapAny | ResponseSuccessful | 
bootstrap_status | RequestBootstrapStatus | ResponseBootstrapStatus | 
chain | RequestChain | ResponseBlockHashes | 
confirmation_active | RequestConfirmationActive | ResponseBlockHashes | 
confirmation_height_currently_processing | RequestConfirmationHeightProcessing | ResponseBlockHash | 
confirmation_history | RequestConfirmationHistory | ResponseConfirmationHistory | 
confirmation_info | RequestConfirmationInfo | ResponseConfirmationInfo | 
confirmation_quorum | RequestConfirmationQuorum | ResponseConfirmationQuorum | 
delegators | RequestDelegators | ResponseDelegators | 
delegators_count | RequestDelegatorsCount | ResponseCount | 
deterministic_key | RequestDeterministicKey | ResponseKeyPair | 
frontier_count | RequestFrontierCount | ResponseCount | 
frontiers | RequestFrontiers | ResponseMultiAccountFrontiers | 
keepalive | RequestKeepAlive | ResponseSuccessful | 
key_create | RequestKeyCreate | ResponseKeyPair | 
key_expand | RequestKeyExpand | ResponseKeyPair | 
ledger | RequestLedger | ResponseLedger | 
peers | RequestPeers | ResponsePeers | 
pending | RequestPending | ResponsePending | 
pending_exists | RequestPendingExists | ResponseExists | 
process | RequestProcess | ResponseBlockHash | 
representatives | RequestRepresentatives | ResponseRepresentatives | 
representatives_online | RequestRepresentativesOnline | ResponseOnlineRepresentatives | 
republish | RequestRepublish | ResponseBlockHashes | 
sign | RequestSign | ResponseSignature | 
stop | RequestStop | ResponseSuccessful | 
successors | RequestSuccessors | ResponseBlockHashes | 
validate_account_number | RequestValidateAccount | ResponseValidation | 
version | RequestVersion | ResponseVersion | 
unchecked | RequestUnchecked | ResponseBlocksMap | 
unchecked_clear | RequestUncheckedClear | ResponseSuccessful | 
unchecked_get | RequestUncheckedGet | ResponseBlock | 
unchecked_keys | RequestUncheckedKeys | ResponseUncheckedKeys | 
unopened | RequestUnopened | ResponseUnopened | 
uptime | RequestUptime | ResponseUptime | 
work_cancel | RequestWorkCancel | ResponseSuccessful | 
work_generate | RequestWorkGenerate | ResponseWork | 
work_peer_add | RequestWorkPeerAdd | ResponseSuccessful | 
work_peers | RequestWorkPeers | ResponseWorkPeers | 
work_peers_clear | RequestWorkPeersClear | ResponseSuccessful | 
work_validate | RequestWorkValidate | ResponseWorkValidation | 
account_create | RequestAccountCreate | ResponseAccount | 
account_list | RequestAccountList | ResponseAccounts | 
account_move | RequestAccountsMove | ResponseAccountsMoved | 
account_remove | RequestAccountRemove | ResponseSuccessful | 
account_representative_set | RequestAccountRepresentativeSet | ResponseBlockHash | 
accounts_create | RequestAccountsCreate | ResponseAccounts | 
password_change | RequestPasswordChange | ResponseSuccessful | 
password_enter | RequestPasswordEnter | ResponseValidation | 
password_valid | RequestPasswordValid | ResponseValidation | 
receive | RequestReceive | ResponseBlockHash | 
receive_minimum | RequestReceiveMinimum | ResponseAmount | 
receive_minimum_set | RequestReceiveMinimumSet | ResponseSuccessful | 
search_pending | RequestSearchPending | ResponseSuccessful | 
search_pending_all | RequestSearchPendingAll | ResponseSuccessful | 
send | RequestSend | ResponseBlockHash | 
wallet_add | RequestWalletAdd | ResponseAccount | 
wallet_add_watch | RequestWalletAddWatch | ResponseSuccessful | 
wallet_balances | RequestWalletBalances | ResponseMultiAccountBalances | 
wallet_change_seed | RequestWalletChangeSeed | ResponseWalletChangeSeed | 
wallet_contains | RequestWalletContains | ResponseExists | 
wallet_create | RequestWalletCreate | ResponseWalletId | 
wallet_destroy | RequestWalletDestroy | ResponseSuccessful | 
wallet_export | RequestWalletExport | ResponseWalletExport | 
wallet_frontiers | RequestWalletFrontiers | ResponseMultiAccountFrontiers | 
wallet_history | RequestWalletHistory | ResponseWalletHistory | 
wallet_info | RequestWalletInfo | ResponseWalletInfo | 
wallet_ledger | RequestWalletLedger | ResponseLedger | 
wallet_lock | RequestWalletLock | ResponseWalletLocked | 
wallet_locked | RequestWalletLocked | ResponseWalletLocked | 
wallet_pending | RequestWalletPending | ResponseWalletPending | 
wallet_representative | RequestWalletRepresentative | ResponseAccount | 
wallet_representative_set | RequestWalletRepresentativeSet | ResponseSuccessful | 
wallet_republish | RequestWalletRepublish | ResponseBlockHashes | 
wallet_work_get | RequestWalletWorkGet | ResponseWalletWork | 
work_get | RequestWorkGet | ResponseWork | 
work_set | RequestWorkSet | ResponseSuccessful | 
krai_from_raw | ~~RequestConvertUnits~~ | ~~ResponseAmount~~ | 2
krai_to_raw | ~~RequestConvertUnits~~ | ~~ResponseAmount~~ | 2
mrai_from_raw | ~~RequestConvertUnits~~ | ~~ResponseAmount~~ | 2
mrai_to_raw | ~~RequestConvertUnits~~ | ~~ResponseAmount~~ | 2
rai_from_raw | ~~RequestConvertUnits~~ | ~~ResponseAmount~~ | 2
rai_to_raw | ~~RequestConvertUnits~~ | ~~ResponseAmount~~ | 2
bootstrap_lazy | RequestBootstrapLazy | ResponseSuccessful | 3
node_id | RequestNodeId | ResponseNodeId | 3
node_id_delete | RequestNodeIdDelete | ResponseSuccessful | 3

### Notes:
1. Only creation of state blocks is supported, use version 1.0.0 for classic SEND/RECEIVE/OPEN/CHANGE blocks.
2. Deprecated (but still functional). Use of provided `CurrencyDivisor` utility class is preferred for unit conversions.
3. Commands are flagged as debug-only, and are subject to change with future versions. No guarantee is provided on the future compatibility or availability of these commands.