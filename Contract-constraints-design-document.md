## Constraints API

**Goal**: Constrain which contract-code-containing attachments can be used with a given state

**Parameters**: State, Contract, AttachmentHash + Signatures

* Each state has a single constraint
* The constraint must be valid for a state to be able to use the attachment
* For ease of development/demos/etc an always true constraint can be used
* A host classpath constraint can be used for testing
* Types of constraints are hash of the attachment or X.500 name
* Contracts will be classloaded by their class name and constructed during verify, a side effect of which is that contracts now must have a default constructor to be valid.
	
In terms of data structures this would look like;

    interface SignedJarAttachment: Attachment {
        val signature: JarAttachmentSignature
    }
    
    interface AttachmentConstraint {
        fun isSatisfiedBy(val attachments: List<SignedAttachment>): Boolean
    }
    
    interface ContractState {
        val contract: String // Representing the class name of the contract (may end up being a data class for extensibility)
        ...
    }

    data class TransactionState {
        val constraint: AttachmentConstraint 
        ...
    }
    
    class AttachmentHashConstraint(val hashes: OrderedSet<SecureHash>): AttachmentConstraint
    class AttachmentIdentityConstraint(val identities: OrderedSet<X500Name>): AttachmentConstraint
    // Plus any other variations. Easy to extend further.

The AttachmentConstraint and SignedAttachment will be components in the merkle tree, the constraint will not be visible if the state is private.

These constraints will be added automatically based on the contract used on the state, while allowing the ability to override the default automatic constraint if needed.

## Attachment loading

**Goal**: Automatically attach the JAR while building a TX, then store in the attachment store. 

**Parameters**: tx, attachment, cordapp

* Contracts don't need to be in the same JAR as the state (obvious but important to state)
* Each cordapp when loaded is hashed and the hash and path are stored in the cordapp context
* When resolving attachments via hash query a cordapp loader to find the path of the JAR (then load it in via standard methods)
* Cordapp loader would need to be built (mostly done already)

This would allow seamless automatic loading of attachments into the transaction builder, and thus the attachment store.

## Applying constraints

When loading the attachment via the attachment classloader the constraints of the state the constraint would need to be checked against
the list of attachment hashes provided and the attachment rejected if the constraints are not matched.

## Process

### Building and storing a TX

1. States will take a constraint parameter
2. TransactionBuilder takes the attachments parameter which should contain the attachments satisfying the constraints
3. When converted to a wire transaction the attachment is resolved via the cordapp loader, and then stored in the attachment store
4. The rest of the building and storing continues as normal

### Verifying a TX

1. Signatures are verified as usual
2. Attachment verification is run by loading the attachment into the sandbox and running verify on the specified class (Q: where will this be stored?)
	2.1. Until the sandbox work is more complete this will be stubbed out and will just load the class from the classloader like normal and run verify
3. Verification continues as normal
	
## Planned Work

1. Extend where necessary to support signed attachments
2. Change contract state to take a class name not contract
3. Add constraints and extend ContractState to include constraint
4. Add attachment loading and signing work to the TransactionBuilder
5. Add constraint verification before the verify is run
6. Load contract by usual app classloader leaving an obvious place to replace with the in-sandbox verification and attachment classloader
7. Cordapp loader (mostly complete)
8. Add build step to sign cordapp JAR in gradle