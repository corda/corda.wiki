We're always looking for open-source CorDapps showcasing Corda features and design patterns.

If you're looking for inspiration, here's a list of CorDapp ideas we think would be interesting. Feel free to build one of these - or anything else you have in mind - and send it to us for inclusion on https://www.corda.net/samples/.

If you hit a wall, reach out on the `#contributing` channel on the Corda Slack (http://slack.corda.net/).

### Ideas

* **Queryable states**: `ContractState`s can implement the `QueryableState` interface. This interface defines how the states are stored in the node's vault, and allow the states to be queried more effectively (see the [persistence API docs](https://docs.corda.net/api-persistence.html)). This CorDapp would be similar to the [IOUState](https://github.com/corda/cordapp-example/blob/release-V3/kotlin-source/src/main/kotlin/com/example/state/IOUState.kt), but would be simpler and would provide examples of querying the vault based on these attributes via both the `ServiceHub` and `CordaRPCOps`
* **Notary-change transactions**: All inputs to a Corda transaction must point to the same notary (see the [list of built-in flows](https://docs.corda.net/api-flows.html#built-in-subflows)). If they do not, they must first be repointed to share a notary using a notary-change transaction. This CorDapp would create a network with two notaries, and provide a flow to easily repoint an input from one notary to another
* **JavaFX front-end**: Most CorDapps allow user interaction via a web front-end. This CorDapp would provide a simple JavaFX front-end instead, like the [Node Explorer](https://github.com/corda/corda/tree/master/tools/explorer)
* **State upgrade sample**: Corda allows both contracts and states to be upgraded (see the [upgrade docs](https://docs.corda.net/upgrading-cordapps.html#contract-and-state-versioning)). A contract-upgrade CorDapp [already exists](https://github.com/corda/contract-upgrades). This CorDapp would be similar, but for state upgrades, such as adding a new field to the state
* **Custom notary algorithm**: 
* **Three-way flows**: 
* **Encumbrances**: 