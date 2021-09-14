Welcome to the rsp4j wiki

## Creating RSP applications with RSP4J
* [[Engine and Configuration]]
* [[Defining the Streams]]
* [[Execution Semantics]]
  * [[Content|https://github.com/streamreasoning/rsp4j/wiki/Execution-Semantics#content]]
  * [[Report|https://github.com/streamreasoning/rsp4j/wiki/Execution-Semantics#report]]
  * [[Tick|https://github.com/streamreasoning/rsp4j/wiki/Execution-Semantics#tick]]
  * [[Scope|https://github.com/streamreasoning/rsp4j/wiki/Execution-Semantics#scope]]
* [[Query Definition in RSP4J]]
  * [[S2R|Stream to Relation Operators]]
  * [[R2R|Relation to Relation Operators]]
  * [[R2S|Relation to Stream Operators]]
  * [[The TVG & SDS | The Time Varying Graph and Streaming Data Set]]
  * [[Query Lifecycle]]

### Extending RSP4J
* [[Adding your own streams]]
* Extend the operators
  * S2R
  * [[R2R|Upward extension R2R example]]
  * R2S
* Implement your own SDS
* Add your own engine

### Using Existing engines with RSP4J
* [[Using CSPARQL with RSP4J]]
* [[Using CQELS with RSP4J]]

## Using the custom RSP4J implementation for fast prototyping
* [[Creating BGPs using the Functional BGP API]]


## Developing with RSP4J
We suggest using [IntelliJ](https://www.jetbrains.com/idea/) for developing with RSP4J as RSP4J uses [Lombok](https://projectlombok.org/) which is supported by default by Intellij. Developers preferring the [Eclipse IDE](https://www.eclipse.org/ide/) still need to add Lombok to the Eclipse environment. Step by step guide on how to do this for Eclipse (or other IDEs) can be found [here](https://projectlombok.org/setup/eclipse). Note, when using eclipse, do not forget to execute the command `mvn eclipse:eclipse` to generate a eclipse project through maven.