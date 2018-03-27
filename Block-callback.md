# What is a block callback?
TODO

# Node configuration
TODO

# Example
The code below constructs a new callback server to listen on, and will notify the registered listener of new blocks.

```java
BlockCallbackServer server = new BlockCallbackServer(7077); //Initialise the callback listening server on port 7077
server.registerListener(new ExampleListener()); //Register a listener
server.start(); //Start the server (in separate thread)
```

The code demonstrated below defines a listener, which will print the block's information to the console.

```java
class ExampleListener implements BlockCallbackListener {

    @Override
    public void onNewBlock(BlockInfo block, String target, InetAddress node) {
        System.out.println("New block received: " + block.getBlockHash()); //Outputs the block hash
        System.out.println("Type: " + block.getBlock().getType().toString()); //Outputs block type
        if(block.getTransactionalAmount() != null) {
            System.out.println("Value: " + block.getTransactionalAmount().toString()); //Outputs associated value
        }
    }

}
```

This gives the following output to the console when a new block is retrieved by the node:

```text
New block received: 8F8C89C0E27C46C5D95DBE30AEE633E0D8BC89B52FA22C884FF9F2BFE57D70CA
Type: send
Value: 1000000000000000000000000000000
```