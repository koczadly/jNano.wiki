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


---

## Command lookup table

<table>
  <tr>
    <th><b>RPC Command</b></th>
    <th><b>Request Class</b></th>
    <th><b>Response Class</b></th>
    <th><b>Notes</b></th>
  </tr>
  
  <tr>
    <td><code>account_balance</code></td>
    <td><sub>ledger.</sub>AccountBalanceRequest</td>
    <td><sub></sub>BalanceResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_block_count</code></td>
    <td><sub>ledger.</sub>AccountBlockCountRequest</td>
    <td><sub></sub>AccountBlockCountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_info</code></td>
    <td><sub>ledger.</sub>AccountInformationRequest</td>
    <td><sub></sub>AccountInformationResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_create</code></td>
    <td><sub>wallet.</sub>AccountCreateRequest</td>
    <td><sub></sub>AccountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_get</code></td>
    <td><sub>compute.</sub>AccountFromKeyRequest</td>
    <td><sub></sub>AccountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_history</code></td>
    <td><sub>ledger.</sub>AccountHistoryRequest</td>
    <td><sub></sub>BlocksResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_list</code></td>
    <td><sub>wallet.</sub>AccountListRequest</td>
    <td><sub></sub>AccountsResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_move</code></td>
    <td><sub>wallet.</sub>AccountMoveRequest</td>
    <td><sub></sub>AccountMoveResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_key</code></td>
    <td><sub>compute.</sub>AccountGetKeyResponse</td>
    <td><sub></sub>AccountGetKeyResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_remove</code></td>
    <td><sub>wallet.</sub>AccountRemoveRequest</td>
    <td><sub></sub>AccountRemoveResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_representative</code></td>
    <td><sub>ledger.</sub>AccountRepresentativeRequest</td>
    <td><sub></sub>AccountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_representative_set</code></td>
    <td><sub>wallet.</sub>AccountRepresentativeSetRequest</td>
    <td><sub></sub>BlockHashResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>account_weight</code></td>
    <td><sub>ledger.</sub>AccountWeightRequest</td>
    <td><sub></sub>AccountWeightResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>accounts_balances</code></td>
    <td><sub>ledger.</sub>AccountsBalancesRequest</td>
    <td><sub></sub>BalancesResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>accounts_create</code></td>
    <td><sub>wallet.</sub>AccountsCreateRequest</td>
    <td><sub></sub>AccountsResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>accounts_frontiers</code></td>
    <td><sub>ledger.</sub>AccountsFrontiersRequest</td>
    <td><sub></sub>AccountFrontiersResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>accounts_pending</code></td>
    <td><sub>ledger.</sub>AccountsPendingRequest</td>
    <td><sub></sub>AccountsPendingResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>available_supply</code></td>
    <td><sub>ledger.</sub>AvailableSupplyRequest</td>
    <td><sub></sub>AvailableSupplyResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>block</code></td>
    <td><sub>ledger.</sub>BlockRetrieveRequest</td>
    <td><sub></sub>BlockResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>blocks</code></td>
    <td><sub>ledger.</sub>BlocksRetrieveRequest</td>
    <td><sub></sub>BlocksMapResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>blocks_info</code></td>
    <td><sub>ledger.</sub>BlocksInfoRequest</td>
    <td><sub></sub>BlocksInfoResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>block_account</code></td>
    <td><sub>ledger.</sub>BlockAccountRequest</td>
    <td><sub></sub>AccountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>block_count</code></td>
    <td><sub>ledger.</sub>BlockCountRequest</td>
    <td><sub></sub>BlockCountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>block_count_type</code></td>
    <td><sub>ledger.</sub>BlockCountByTypeRequest</td>
    <td><sub></sub>BlockCountByTypeResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>bootstrap</code></td>
    <td><sub>node.</sub>NodePeerBootstrapRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>bootstrap_any</code></td>
    <td><sub>node.</sub>NodePeerBootstrapInitializeRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>chain</code></td>
    <td><sub>ledger.</sub>BlockChainRequest</td>
    <td><sub></sub>BlockHashesResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>delegators</code></td>
    <td><sub>ledger.</sub>AccountDelegatorsRequest</td>
    <td><sub></sub>AccountDelegatorsResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>delegators_count</code></td>
    <td><sub>ledger.</sub>AccountDelegatorsCountRequest</td>
    <td><sub></sub>CountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>deterministic_key</code></td>
    <td><sub>compute.</sub>AccountFromSeedRequest</td>
    <td><sub></sub>AccountKeyPairResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>frontiers</code></td>
    <td><sub>ledger.</sub>AccountFrontiersRequest</td>
    <td><sub></sub>AccountFrontiersResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>frontier_count</code></td>
    <td><sub>ledger.</sub>FrontierCountRequest</td>
    <td><sub></sub>CountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>history</code></td>
    <td><sub>ledger.</sub>BlockHistoryRequest</td>
    <td><sub></sub>BlockHistoryResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>mrai_from_raw</code></td>
    <td rowspan="6"><sub>compute.</sub>UnitConversionRequest</td>
    <td rowspan="6"><sub></sub>UnitConversionResponse</td>
    <td rowspan="6"><a href="#note-1">†1</a></td>
  </tr>
  <tr>
    <td><code>mrai_to_raw</code></td>
  </tr>
  <tr>
    <td><code>krai_from_raw</code></td>
  </tr>
  <tr>
    <td><code>krai_to_raw</code></td>
  </tr>
  <tr>
    <td><code>rai_from_raw</code></td>
  </tr>
  <tr>
    <td><code>rai_to_raw</code></td>
  </tr>
  <tr>
    <td><code>keepalive</code></td>
    <td><sub>node.</sub>NodePeerKeepAlive</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>key_create</code></td>
    <td><sub>compute.</sub>AccountCreateAdhocRequest</td>
    <td><sub></sub>AccountKeyPairResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>key_expand</code></td>
    <td><sub>compute.</sub>AccountKeyExpandRequest</td>
    <td><sub></sub>AccountKeyPairResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>ledger</code></td>
    <td><sub>ledger.</sub>LedgerAccountsRequest</td>
    <td><sub></sub>LedgerAccountsResponse</td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="6"><code>block_create</code></td>
    <td><i><sub>compute.sign.</sub>BlockCreateRequest</i></td>
    <td rowspan="6"><sub></sub>BlockCreateResponse</td>
    <td rowspan="6"><a href="#note-2">†2</a></td>
  </tr>
  <tr>
    <td><sub>compute.sign.</sub>StateBlockCreateRequest</td>
  </tr>
  <tr>
    <td><sub>compute.sign.</sub>SendBlockCreateRequest</td>
  </tr>
  <tr>
    <td><sub>compute.sign.</sub>ReceiveBlockCreateRequest</td>
  </tr>
  <tr>
    <td><sub>compute.sign.</sub>OpenBlockCreateRequest</td>
  </tr>
  <tr>
    <td><sub>compute.sign.</sub>ChangeBlockCreateRequest</td>
  </tr>
  <tr>
    <td><code>payment_begin</code></td>
    <td><sub>wallet.</sub>PaymentBeginRequest</td>
    <td><sub></sub>AccountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>payment_init</code></td>
    <td><sub>wallet.</sub>PaymentInitializeRequest</td>
    <td><sub></sub>PaymentStatusResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>payment_end</code></td>
    <td><sub>wallet.</sub>PaymentEndRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>payment_wait</code></td>
    <td><sub>wallet.</sub>PaymentWaitRequest</td>
    <td><sub></sub>PaymentStatusResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>process</code></td>
    <td><sub>network.</sub>BlockProcessRequest</td>
    <td><sub></sub>BlockHashResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>receive</code></td>
    <td><sub>wallet.</sub>BlockReceiveRequest</td>
    <td><sub></sub>BlockHashResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>receive_minimum</code></td>
    <td><sub>node.</sub>NodeMinimumReceiveRequest</td>
    <td><sub></sub>NodeMinimumReceiveResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>receive_minimum_set</code></td>
    <td><sub>node.</sub>NodeSetMinimumReceiveRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>representatives</code></td>
    <td><sub>ledger.</sub>FetchRepresentativesRequest</td>
    <td><sub></sub>FetchRepresentativesResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>representatives_online</code></td>
    <td><sub>network.</sub>OnlineRepresentativesRequest</td>
    <td><sub></sub>AccountsResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_representative</code></td>
    <td><sub>wallet.</sub>WalletFetchDefaultRepresentativeRequest</td>
    <td><sub></sub>AccountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_representative_set</code></td>
    <td><sub>wallet.</sub>WalletSetRepresentativeRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>republish</code></td>
    <td><sub>ledger.</sub>BlockRepublishRequest</td>
    <td><sub></sub>BlockHashesResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>search_pending</code></td>
    <td><sub>wallet.</sub>SearchPendingWalletRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>search_pending_all</code></td>
    <td><sub>wallet.</sub>SearchPendingRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>send</code></td>
    <td><sub>wallet.</sub>BlockSendRequest</td>
    <td><sub></sub>BlockHashResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>stop</code></td>
    <td><sub>node.</sub>NodeShutdownRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>validate_account_number</code></td>
    <td><sub>compute.</sub>AccountValidateRequest</td>
    <td><sub></sub>ValidationResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>successors</code></td>
    <td><sub>ledger.</sub>BlockSuccessorsRequest</td>
    <td><sub></sub>BlockHashResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>version</code></td>
    <td><sub>node.</sub>NodeVersionRequest</td>
    <td><sub></sub>NodeVersionResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>peers</code></td>
    <td><sub>node.</sub>NodeFetchOnlinePeersRequest</td>
    <td><sub></sub>NodeFetchOnlinePeersResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>pending</code></td>
    <td><sub>ledger.</sub>AccountPendingBlocksRequest</td>
    <td><sub></sub>AccountPendingBlocksResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>pending_exists</code></td>
    <td><sub>ledger.</sub>BlockPendingExistsRequest</td>
    <td><sub></sub>ExistsResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>unchecked</code></td>
    <td><sub>ledger.</sub>BlockFetchUncheckedRequest</td>
    <td><sub></sub>BlocksMapResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>unchecked_clear</code></td>
    <td><sub>ledger.</sub>BlockClearUncheckedRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>unchecked_get</code></td>
    <td><sub>ledger.</sub>BlockRetrieveUncheckedRequest</td>
    <td><sub></sub>BlockResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>unchecked_keys</code></td>
    <td><sub>ledger.</sub>BlockFetchUncheckedKeyRequest</td>
    <td><sub></sub>BlockFetchUncheckedKeyResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_add</code></td>
    <td><sub>wallet.</sub>WalletAddAccountRequest</td>
    <td><sub></sub>AccountResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_add_watch</code></td>
    <td><sub>wallet.</sub>WalletAddWatchAccountRequest</td>
    <td><sub></sub>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_balance_total</code></td>
    <td><sub>wallet.</sub>WalletBalanceRequest</td>
    <td><sub></sub>BalanceResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_balances</code></td>
    <td><sub>wallet.</sub>WalletAccountBalancesRequest</td>
    <td><sub></sub>BalancesResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_change_seed</code></td>
    <td><sub>wallet.</sub>WalletChangeSeedRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_contains</code></td>
    <td><sub>wallet.</sub>WalletContainsAccountRequest</td>
    <td><sub></sub>ExistsResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_create</code></td>
    <td><sub>wallet.</sub>WalletCreateRequest</td>
    <td><sub></sub>WalletResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_destroy</code></td>
    <td><sub>wallet.</sub>WalletDestroyRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_export</code></td>
    <td><sub>wallet.</sub>WalletExportRequest</td>
    <td><sub></sub>WalletExportResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_frontiers</code></td>
    <td><sub>wallet.</sub>WalletFetchFrontiersRequest</td>
    <td><sub></sub>AccountFrontiersResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_ledger</code></td>
    <td><sub>wallet.</sub>WalletLedgerAccountsRequest</td>
    <td><sub></sub>LedgerAccountsResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_pending</code></td>
    <td><sub>wallet.</sub>WalletPendingBlocksRequest</td>
    <td><sub></sub>WalletPendingBlocksResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_republish</code></td>
    <td><sub>wallet.</sub>WalletRepublishBlocksRequest</td>
    <td><sub></sub>BlockHashesResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_work_get</code></td>
    <td><sub>wallet.</sub>WalletFetchWorkRequest</td>
    <td><sub></sub>WalletFetchWorkResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>password_change</code></td>
    <td><sub>wallet.</sub>WalletPasswordChangeRequest</td>
    <td>WalletChangeResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>password_enter</code></td>
    <td><sub>wallet.</sub>WalletUnlockRequest</td>
    <td><sub></sub>ValidationResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>password_valid</code></td>
    <td><sub>wallet.</sub>WalletPasswordValidateRequest</td>
    <td><sub></sub>ValidationResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_lock</code></td>
    <td><sub>wallet.</sub>WalletLockRequest</td>
    <td><sub></sub>WalletLockedResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>wallet_locked</code></td>
    <td><sub>wallet.</sub>WalletLockedRequest</td>
    <td><sub></sub>WalletLockedResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>work_cancel</code></td>
    <td><sub>compute.</sub>WorkCancelRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>work_generate</code></td>
    <td><sub>compute.</sub>WorkGenerateRequest</td>
    <td><sub></sub>WorkResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>work_get</code></td>
    <td><sub>wallet.</sub>AccountWorkFetchRequest</td>
    <td><sub></sub>WorkResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>work_set</code></td>
    <td><sub>wallet.</sub>AccountWorkSetRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>work_peer_add</code></td>
    <td><sub>node.</sub>NodeAddWorkPeerRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>work_peers</code></td>
    <td><sub>node.</sub>NodeFetchWorkPeersRequest</td>
    <td><sub></sub>NodeWorkPeersResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>work_peers_clear</code></td>
    <td><sub>node.</sub>NodeClearWorkPeersRequest</td>
    <td>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>work_validate</code></td>
    <td><sub>compute.</sub>WorkValidateRequest</td>
    <td><sub></sub>ValidationResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>confirmation_history</code></td>
    <td><sub>network.</sub>ConfirmationHistoryRequest</td>
    <td><sub></sub>ConfirmationHistoryResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>block_confirm</code></td>
    <td><sub>network.</sub>BlockConfirmRequest</td>
    <td><sub></sub>RpcResponse</td>
    <td></td>
  </tr>
  <tr>
    <td><code>stats</code></td>
    <td><sub>node.</sub>NodeStatisticsRequest</td>
    <td><sub></sub>NodeStatisticsResponse</td>
    <td></td>
  </tr>
</table>

### Note definitions
- <a name="note-1">**†1**</a> Unit conversion requests are deprecated, use native `CurrencyDivisor` utility instead
- <a name="note-2">**†2**</a> `BlockCreateRequest` is abstract - use the appropriate subclass for signing block types:
  - `StateBlockCreateRequest` for new STATE (universal) blocks
  - `SendBlockCreateRequest` for SEND blocks
  - `ReceiveBlockCreateRequest` for RECEIVE blocks
  - `OpenBlockCreateRequest` for OPEN blocks
  - `ChangeBlockCreateRequest` for CHANGE blocks