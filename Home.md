# Welcome to the jNano wiki!

## Obtaining data from the node
**[Head over to the query requests page](https://github.com/koczadly/jNano/wiki/Query-requests)**

## Receiving real-time block data
**[Head over to the block callbacks page](https://github.com/koczadly/jNano/wiki/Block-callback)**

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