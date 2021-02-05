# Welcome to the jNano wiki!

## Built-in utilities
- **[&gt; Blocks](https://github.com/koczadly/jNano/wiki/Utilities#blocks)**
- **[&gt; Proof-of-work (validation and generation)](https://github.com/koczadly/jNano/wiki/Utilities#proof-of-work)**
- **[&gt; Accounts](https://github.com/koczadly/jNano/wiki/Utilities#accounts)**
- **[&gt; Wallets](https://github.com/koczadly/jNano/wiki/Utilities#wallets)**
- **[&gt; Unit conversion](https://github.com/koczadly/jNano/wiki/Utilities#unit-conversion)**

## Obtaining data from the node
- **[&gt; Query requests](https://github.com/koczadly/jNano/wiki/Query-requests)**

## Receiving real-time data
- **[&gt; WebSocket communication](https://github.com/koczadly/jNano/wiki/WebSocket-communication)**
- **[&gt; Callback server](https://github.com/koczadly/jNano/wiki/Block-callback)** (not recommended)

## Importing the library
This library is hosted on the Maven Central repository. To import your project in maven, add the following dependency to your `pom.xml` file:
```xml
<dependency>
    <groupId>uk.oczadly.karl</groupId>
    <artifactId>jnano</artifactId>
    <version>LATEST</version>
</dependency>
```

The following should also be added to your `module-info.java`, if using a version above JDK 9:
```java
requires uk.oczadly.karl.jnano;
```

## Contributing
This project is in active development, despite infrequent updates. If you feel something is missing or would like to correct a bug, either submit an issue or pull request and I'll respond shortly after. Thank you :)