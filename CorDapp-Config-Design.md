Cordapps often require configuration, for example to decide which notary to select. This design doc is to propose an extension to the CorDapp system to provide per cordapp configuration by default.

## Goals

* Extend the configuration system to allow cordapp specific blocks of configuration in node.conf.
* Provide access to this configuration when in an app context.
* Add a cordapp manifest file.
* Clarify the cordapp naming scheme.

## Non-goals

* Provide a per-cordapp config file
* Provide a database override option

## Background

This is primarily a quality of life feature for cordapp developers that has been requested many times since the first cordapps were written. 

## Design

[Typesafe config](https://github.com/typesafehub/config) allows for nested named config blocks. This allows us to reserve a block (such as "cordapps") under which each cordapp can reserve a namespace for its configuration to which a node operator can add configuration options. 

At runtime configuration should be accessible from flows and services. Contracts and states should not use config because it potentially introduces non-deterministic contract verification per node, but this will not be enforced by this design - that can be done by the contract sandbox.

The config will be stored on the ``CordappContext`` which is accessible from ``CordappProvider.getAppContext()``, below are the proposed interface changes;

    interface CordappContext {
        ...
        val typeSafeConfig: com.typesafe.config.Config
    }

The ``CordappProvider`` will load the configuration when the app context is generated (which is at startup for local Cordapps). Cordapps that are exclusively stored in the attachment store will not have a configuration available.

The ``CordappProviderImpl`` will now need to load the node configuration and parse it - the node does not have access to it's base typesafe config object and only receives a ``FullNodeConfiguration`` which is not useful for this feature. The configuration should be passed to the provider constructor to allow it to be created differently in tests and node execution. 

This does not belong on the ``Cordapp`` object because the ``Cordapp`` is a representation of the cordapp JAR, the ``CordappContext`` is a representation of metadata about that cordapp that can change per runtime. 

The namespacing will require some way to identify cordapps that is friendly to node operators and also identifies the cordapp. Using the name of the application JAR would be a first potential option because it is a) unique by default, b) versioned. Though this may result in unfriendly names so this could be override by the cordapp name (which is intended to be unique) and the version from a manifest file - but this work has yet to be done. Names, as proposed here, would be in the form of maven coordinates, which would be enforced. This would ensure uniqueness per cordapp and version. These coordinates are standard for JVM projects due to a sginificant amount of tooling requiring such coordinates (eg; Artifactory, gradle, maven, etc).

Typesafe allows for substitution of variables within the same configuration which will partially mitigate the repetition caused by cordapps having a config section each, but this alone is unlikely to be enough. Instead there will be an optional shared cordapp config block that will be applied to all config sections. 

The structure of the new node.conf after this will be;

    ... standard corda node config
    "cordapps": {
        "net.corda:finance:1.0": {
            "default_currency": "GBP"
        }   
    }
    "cordapp_shared": {
        "notary": "A_NOTARY_NAME"   
    }

### Config hierarchy 

Even though we will be initially including one of the configuration sources initially there will be a hierachy of config overriding as an end goal;

1. Hard coded config in the cordapp JAR
2. Shared config
3. Node.conf cordapp block
4. Per cordapp config file
5. Database overrides (not mentioned else where but including to ensure the design is consistent if added later)

### Cordapp naming and versioning

As mentioned above the maven coordinates scheme is being suggested due to it's prevalence and that most applications already have a coordinates. This would also allow us to encode the version and name into one field and parse it at runtime. An alternative would be to specify each individually.

This name would be stored in a manifest file within the JAR in META-INF (as is standard for metadata). This would be separate to the main manifest file to avoid overloading the meaning of the main manifest file. It has the purpose of holding meta data about running the application on the JVM. A new cordapp.mf file would be created that specifies the name/coordinates and in future iterations, the lowest and target versions of Corda, and potentially any other metadata about the cordapp.

This would look like;

    META-INF/cordapp.mf
    
    Name: net.corda:finance:1.0
    Target-Version: 1.0
    Minimum-Version: 1.0

To keep things simple our gradle plugin called "Cordformation" (soon to be split into two plugins) will generate this file automatically for a cordapp. 

## Testing

This feature will be tested via unit and integration tests. I propose;

* Test the manifest feature in a suite of unit tests covering all cases
* Test the config loading in unit tests (to test the overriding logic)
* Test the config loading in integrationTests during a flow to demonstrate it working as intended

## Extensions

* Per cordapp config files that override the node.conf
* better shared config support (perhaps via a third block which cordapps can request to read)
* Config sourced from the cordapp JAR that is the base/defaults of the config the cordapp receives.

## Work Required

1. Split out cordapp related code from cordformation into cordapp plugin
2. Update cordapp plugin to auto generate and add the manifest file to cordapps as they are built
3. Load the field via the CordappLoader
4. Add the field to the Cordapp (group:name and version separately)
5. Add a Config field to the CordappContext
6. Load the shared block into all cordapp configs in the CordappProvider
7. Load the individual cordapp config into the CordappProvider