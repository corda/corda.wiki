We're always looking for contributions to Corda, whether it's new features, bug fixes, refactors or open-source CorDapps. Past community CorDapps and Corda projects are listed on the [code page](https://www.corda.net/samples).

If you're looking for inspiration, here's a list of ideas for features and CorDapps (each CorDapp demonstrates a feature or pattern for which no samples currently exist). Feel free to build one of these - or anything else you have in mind! - and include it in the Corda open-source project. If it's a feature, you'll need to PR it back in by following the [contributing instructions](https://docs.corda.net/contributing.html). If it's a CorDapp, send it to us for inclusion on our [code page](https://www.corda.net/samples/).

If you'd like to contribute bug fixes and refactors instead, please see our [good first issues](https://github.com/corda/corda/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22).

If you hit a wall, reach out on the `#contributing` channel on the [Corda Slack](http://slack.corda.net/).

### Feature ideas

* **Case-insensitive vault queries**: The ability to query states from the node's vault in a case-insensitive way. See this [StackOverflow example](https://stackoverflow.com/questions/50600931/how-to-query-based-on-a-field-but-ignorecase-using-querycriteriautils)
* **Extend Dockerform**: Extend the [Dockerform task](https://docs.corda.net/head/generating-a-node.html#the-dockerform-task) to support the `sshdPort` configuration option (supported by regular Cordform), allowing the node shell to be enabled on the Dockerised node

### CorDapp ideas

* **Maven template**: A version of the CorDapp template that uses Maven as its build system
* **Eclipse template**: A version of the CorDapp template set up for Eclipse development
* **JS or Ruby node webserver in Graal**: Writing a node front-end normally requires importing the `CordaRPCOps` library, meaning that node front-ends must be written at least partly in Java. However, the GraalVM could be used to write front-ends entirely in JavaScript or Ruby. See the discussion [here](https://groups.io/g/corda-dev/topic/corda_scripting_languages/21231730?p=,,,20,0,0,0::recentpostdate%2Fsticky,,,20,2,0,21231730)
* **Queryable states**: `ContractState`s can implement the `QueryableState` interface. This interface defines how the states are stored in the node's vault, and allow the states to be queried more effectively (see the [persistence API docs](https://docs.corda.net/api-persistence.html)). This CorDapp would be similar to the [IOUState](https://github.com/corda/cordapp-example/blob/release-V3/kotlin-source/src/main/kotlin/com/example/state/IOUState.kt), but would be simpler and would provide examples of querying the vault based on these attributes via both the `ServiceHub` and `CordaRPCOps`
* **Notary-change transactions**: All inputs to a Corda transaction must point to the same notary (see the [list of built-in flows](https://docs.corda.net/api-flows.html#built-in-subflows)). If they do not, they must first be repointed to share a notary using a notary-change transaction. This CorDapp would create a network with two notaries, and provide a flow to easily repoint an input from one notary to another
* **JavaFX front-end**: Most CorDapps allow user interaction via a web front-end. This CorDapp would provide a simple JavaFX front-end instead, like the [Node Explorer](https://github.com/corda/corda/tree/master/tools/explorer)
* **Custom notary algorithm**: Corda has experimental support for [custom notary algorithms](https://docs.corda.net/tutorial-custom-notary.html). This CorDapp would provide a custom notary algorithm. It could be distributed or non-distributed, validating or non-validating, useful or stupid :)
* **Three-way flows**: Most CorDapps only show flows between two parties. This CorDapp would demonstrate a flow between three parties where each party plays a different role. Perhaps `A` coordinates the transaction, `B` provides the inputs, and `C` signs
* **Encumbrances**: `ContractState`s may be [*encumbered* by another state](https://github.com/corda/corda/blob/master/core/src/main/kotlin/net/corda/core/contracts/TransactionState.kt#L48), meaning that both states must be spent at the same time. This CorDapp would show how this feature could be used, for example as a time-lock mechanism
* **Composite keys**: Corda allows the use of [composite keys](https://docs.corda.net/api-core-types.html#compositekey) to specify complex signing scenarios (e.g. signature required from Alice OR (Bob AND Carl). This CorDapp would show how an asset on the ledger could be controlled using a composite key
* **Braid reactive CorDapp**: [Braid](https://gitlab.com/bluebank/braid) makes it easy to stream node updates to the frontend. This CorDapp would exploit this capability, for example by serving anonymous transaction stats from a notary to a webpage