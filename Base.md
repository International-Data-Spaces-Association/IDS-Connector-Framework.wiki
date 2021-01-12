The `base` module contains utility for communication within the IDS. (Un)registering your connector and resources of your connector at a broker, acquiry of DAT at a DAPS, loading the IDS Key- and Truststore, build and parsing multipart messages and sending messages via HTTP and MQTT.

# Usage

## Importing the `base` module

via maven:

```xml
<dependency>
    <groupId>de.fraunhofer.isst.ids.framework</groupId>
    <artifactId>base</artifactId>
    <version>${framework.version}</version>
</dependency>
```

## Using the functionality of the `base` module

A connector configuration in the form of a `ConfigurationModel` object is required for using the IDS Framework. If you only import the base module you can create a configuration using the `ConfigurationModelBuilder` from the IDS InformationModel lib, or use the `Serializer` to parse a configuration from a JsonLD String. Whenever an imported configuration is required in the code snippets, it will be referenced with a `config` variable.

## Communication/Broker

### BrokerIDSMessageUtils
Utility class which provides static methods for building IDS Broker specific Infomodel messages. This class is used by the `IDSBrokerServiceImpl` class.

### IDSBrokerServiceImpl
Short introduction of this class (description, constructor, necessary methods)

Create an `IDSBrokerServiceImpl` instance with your `ConfigurationContainer`, `ClientProvider`, and `DapsTokenProvider`.

```java
var idsBrokerServiceImpl= new IDSBrokerServiceImpl(container, provider);
```

## Communication/HTTP

### IDSHttpServiceImpl
Short introduction of this class (description, constructor, necessary methods)

Create an `IDSHttpServiceImpl` instance using your clientprovider and send your built message.

```java
var idsHttpServiceImpl= new IDSHttpServiceImpl(provider);
idsHttpServiceImpl.send(message, "https://receiving-connector");
```

### InfomodelMessageBuilder
Create an Infomodel message using the `InfomodelMessageBuilder`.

```java
var header = new RequestMessageBuilder()
            ._issued_(IDSUtils.getGregorianNow())
            ._modelVersion_("Infomodel Version of your Connector")
            ._issuerConnector_("your://connector/id")
            ._senderAgent_("your://connector/id")
            ._securityToken_(token)
            .build();
var builder = new InfomodelMessageBuilder(header, new Serializer());
builder.addPayload("Your Payload");
var message = builder.getRequestBody();
```

## Communication/MQTT

### IDSMQTTCommunication
Short introduction of this class (description, constructor, necessary methods)

Implements IDS communication for the MQTT Protocol.

## Configuration

### ConfigProducer
Short introduction of this class (description, constructor, necessary methods)

Parses the configuration and initialize the key- and truststores specified in the `ConfigProperties` via Spring application.properties.

### ConfigProperties
Short introduction of this class (description, constructor, necessary methods)

Sets of Properties to configure the imported configuration at startup.

### ConfigurationContainer
Short introduction of this class (description, constructor, necessary methods)

The ConfigurationContainer wraps the current configuration with the respective key- and truststore, and manages changes of the configuration.

### KeyStoreManager (Loading Key- and Truststore)
 The `KeyStoreManager` loads the IDSKeyStore and IDSTrustStore, provides the TrustManager (for building OkHttpClients in `IDSUtils`) and the PrivateKey and Certificate of the Connector used in `TokenManagerService`.

The IDSKeyStore contains the Connectors PrivateKey and Certificate which are used to identify the Connector in the IDS Context (e.g when requesting a DAT Token, see `TokenManagerService`)

The IDSTrustStore contains the trusted certificates, which are used when creating an OkHttpClient using the `IDSUtils`.

Use your configuration as well as passwords for key- and truststore and the alias of your private key inside the keystore to initialize a `KeyStoreManager`.

```java
var manager = new KeyStoreManager(config, keyStorePw, trustStorePw, keyAlias);
```
### ConfigurationContainer
Short introduction of this class (description, constructor, necessary methods)

Using the `ConfigurationModel` and `KeyStoreManager`, create a `ConfigurationContainer` used for passing configuration and certificates around.

```java
var container = new ConfigurationContainer(config, manager);
```
for creating HTTPClient the ClientProvider is used. 
```java
var provider = new ClientProvider(container);
container.setClientProvider(provider);
```

### SerializerProvider
Short introduction of this class (description, constructor, necessary methods)

## Daps

### DapsValidator
Short introduction of this class (description, constructor, necessary methods)

### DapsVerifier
Short introduction of this class (description, constructor, necessary methods)

### TokenManagerService (Acquiry of a DAPS Token)
Short introduction of this class (description, constructor, necessary methods)
Gets DAT Tokens to include them into the ResponseMessages that get sent.

Use your configuration and `KeyStoreManager` to acquire a jwt string from a DAPS.

```java
var jwtString = TokenManagerService.aquireToken(container, provider, "https://some-daps-url");
var token = new DynamicAttributeTokenBuilder()
            ._tokenFormat_(TokenFormat.JWT)
            ._tokenValue_(jwtString)
            .build();
```

### TokenProvider
Short introduction of this class (description, constructor, necessary methods)
Gets the public key from the DAPS for validating DAT Tokens of incoming messages.
Gets DAT Tokens to include them into the ResponseMessages that get sent.

## Util

### ClientProvider
Short introduction of this class (description, constructor, necessary methods)

### IDSUtils
Short introduction of this class (description, constructor, necessary methods)

### MultipartStringParser
Short introduction of this class (description, constructor, necessary methods)

Use the `MultipartStringParser` utility to parse a Multipart Message from a String.

```java
var multipartString = response.body().string();
Map<String,String> multipartMap = MultipartStringParser.stringToMultipart(multipartString);
```


### Specify your DAPS URL

Put the URL of the DAPS jwt and public key endpoints into your `application.properties` file.

```yaml
###
# DAPS
###
daps.token.url=https://your-daps-url
daps.key.url=https://your-daps-url/.well-known/jwks.json
```

### Import a configuration and initialize key- and truststores

Create a json file containing your initial configuration as JsonLD and point to it inside your application properties. An example configuration file can be found [here](./Messaging-Spring#import-a-configuration-and-provide-it-as-a-spring-bean-for-autowiring).

```yaml
###
#   Configuration Properties
###
configuration.path = configmodel.json
configuration.keyStorePassword = keystorePassword
configuration.keyAlias = keyAlias
configuration.trustStorePassword = trustStorePassword
```

### Create Messagehandlers

Take a look at the documentation of [messaging-spring](./Messaging-Spring#implement-messagehandlers-for-the-messagetypes-you-want-your-connector-to-support) for this part.