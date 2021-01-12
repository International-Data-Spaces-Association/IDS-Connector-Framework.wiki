# IDS Framework

The IDS Framework aims to simplify the development of an IDS Connector. The Framework provides basic functionality encompassing the creating and handling of IDS messages and communication to the DAPS and Brokers. However, different Connectors can have various requirements regarding protocols and data endpoint types for data exchange. Therefore, the final implementation of the data exchange remains at applications using the Framework.
It will be developed continuously to improve and simplify the development of IDS Connectors.

## Modules

The IDS Framework consists of multiple modules which are briefly described on this page:
- [base](./Modules/Base): Contains the standard IDS functionalities. This includes methods for sending IDS messages to another IDS Connector and the IDS Broker, receiving and validating DAPS tokens, processing keys and reading a configuration for the Connector. This module uses Spring Boot which allows to wrap the classes into Spring Boot components for quick development.
- [configurationmanager](./Modules/Configurationmanager): Utility for connecting to a Configurationmanager, modifying the configuration of your connector via webapp and more (currently an unreleased WIP project).
- [messaging](./Modules/Messaging): Provides core components for message handling in the IDS Frameworks like message IDSController, MessageDispatcher, MessageHandler and a validation for DAPS token. MessageHandler have to be implemented by the user, own Dispatcher and Resolver can be implemented. The implementation of them has to be application specific.

For detailed information about the modules and how to use them take a look at their respective pages.

## Architecture

Each of these modules bundles classes and functions for a specific purpose. The following figure shows the modules and dependencies of the IDS framework one below the other. The modules of the framework are shown in yellow while blue shows dependencies external to the project. The dependencies can be read vertically. For example, the Base module has a dependency on Spring Boot and on the Infomodel Serializer and the Infomodel Serializer has a dependency on the Infomodel Java. Another example is the module Configmanager which needs the module Base and no other dependencies. For better understanding only the direct, larger dependencies are included in the figure.


![IDS Framework Architecture](https://gitlab.cc-asp.fraunhofer.de/fhg-isst-ids/ids-framework/-/wikis/uploads/93f71fc9585ca00fe209cfd9d2d445b1/IDS_Framework_architecture_and_dependencies_v2_SBi.png)

## Maven Repository

Before using any module of the IDS Framework in your project, the `isst-nexus-public` repository must be added to the repositories in your `pom.xml` file.

```xml
<repositories>
    <repository>
        <id>isst-nexus-public</id>
        <name>isst-public</name>
        <url>https://mvn.ids.isst.fraunhofer.de/nexus/repository/ids-public/</url>
    </repository>
</repositories>
```