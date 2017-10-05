Cordapps often require configuration, for example to decide which notary to select. This design doc is to propose an extension to the CorDapp system to provide per cordapp configuration by default.

## Goals

* Extend the configuration system to allow cordapp specific blocks of configuration in node.conf.
* Provide access to this configuration when in an app context.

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

The namespacing will require some way to identify cordapps that is friendly to node operators and also identifies the cordapp. Using the name of the application JAR would be a first potential option because it is a) unique by default, b) versioned. Though this may result in unfriendly names so this could be override by the cordapp name (which is intended to be unique) and the version from a manifest file - but this work has yet to be done. For now a first implementation would be to use the JAR name

If cordapps are allowed to specify which configuration block to use this opens up the option to share configs between cordapp versions but _also_ allows cordapps to read the configuration of other cordapps. This may not be desirable. For this reason the configuration block should be written into the cordapp JAR to ensure it cannot be trivially changed. This leads to the conclusion that a cordapp manifest file needs to exist. 

## Work Required

// TODO: The rest of this document