# Utilities
## Blocks
Blocks can be represented by the built-in Block model classes: [`StateBlock`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/block/StateBlock.html), [`OpenBlock`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/block/OpenBlock.html), [`ChangeBlock`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/block/ChangeBlock.html), [`SendBlock`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/block/SendBlock.html), [`ReceiveBlock`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/block/ReceiveBlock.html).

### Creation & construction
The above mentioned block classes all offer a range of constructors to create and populate the relevant fields. In addition, the [`StateBlockBuilder`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/block/StateBlockBuilder.html) utility class can be used to build instances of `StateBlock` classes, accepting a variety of different arguments. If constructing from a JSON block, you can call the [`Block.parse(String)`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/block/Block.html#parse-java.lang.String-) static method.

### Hashing
Blocks can be directly hashed without the use of an external node or tool through the [`getHash()`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/block/Block.html#getHash--) method of the Block classes. Simply construct an instance through one of the above methods, then call `getHash()` on the block to calculate and retrieve the hash.

### Signing
TODO

### Proof of work
Proof of work solutions can be represented by the [`WorkSolution`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/work/WorkSolution.html) class, and work difficulties can be represented by the [`WorkDifficulty`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/work/WorkDifficulty.html) class. Both of these model classes offer a range of methods to run direct calculations, without requiring a connection to a node.

## Accounts
Nano accounts can be represented by the [`NanoAccount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/NanoAccount.html) class, which allows you to split and convert the address between different formats. This class supports any prefix, as long as the format and checksum computation remains the same as the official Nano network.

### Construction
To construct this class, use one of the available static parsing methods. For most use cases, the [`parse(String)`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/NanoAccount.html#parse-java.lang.String-) function would be appropriate. Constructors are also offered for creating an account from a given array of bytes, or for changing the protocol identifier prefix.
### Validation
If you wish to validate an address, static methods are also provided. [`isValidNano(String)`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/NanoAccount.html#isValidNano-java.lang.String-) will check that an account's format and checksum is valid *and* ensure that the prefix is either `nano` or `xrb`. The [`isValid(String, String...)`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/NanoAccount.html#isValid-java.lang.String-java.lang.String...-) method will also check validity of the address, and compare against the array of allowed prefixes (if provided).

## Unit conversion
For representing quantities of the currency and performing unit conversions, the [`NanoAmount`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/NanoAmount.html) class can be used. A range of static methods are provided to parse an amount of Nano ([`valueOfNano(BigDecimal)`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/NanoAmount.html#valueOfNano-java.math.BigDecimal-)) or Raw ([`valueOfRaw(BigInteger)`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/model/NanoAmount.html#valueOfRaw-java.math.BigInteger-)) into an object. The class provides various instance methods for formatting and converting to different types.

The following example will convert Nano into raw:
```java
NanoAmount amount = NanoAmount.valueOfNano(new BigDecimal("27.4"));

String str = amount;                // "27.4 Nano"
BigInteger raw = amount.getAsRaw(); // 27400000000000000000000000000000
```

## Constants
The [`NanoConstants`](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/util/NanoConstants.html) class provides a range of different `static final` constants which provide access to common accounts and block hashes.

## Account versions/epochs
The [AccountEpoch](https://www.javadoc.io/doc/uk.oczadly.karl/jnano/latest/uk/oczadly/karl/jnano/util/AccountEpoch.html) enum class contains a list of current known account epoch versions, with the associated identifiers and signer accounts.