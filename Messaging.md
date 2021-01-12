The `messaging` module contains the core components of the IDS Framework messagehandling. The `MessageDispatcher` can dispatch incoming Infomodel `RequestMessage`s to the different specified `MessageHandler`s. Interfaces exist for the MessageHandler and MessageDispatcher to implement user specific functionality. 
This makes it much more easier to create an IDS connector with this IDS Framework. The only thing that is left to do for the developer before starting an IDS connector, which was created with this IDS Framework as dependency, is to create at least one MessageHandler class for a specific message type.

# Usage

## Importing the `messaging` module

via maven:

```xml
<dependency>
    <groupId>de.fraunhofer.isst.ids.framework</groupId>
    <artifactId>messaging</artifactId>
    <version>${framework.version}</version>
</dependency>
```

## Handling

### IDSController
Short introduction of this class (description, constructor, necessary methods)

### IDSEndpointService
Short introduction of this class (description, constructor, necessary methods)

### MessageDispatcher
Short introduction of this class (description, constructor, necessary methods)

Receives the incoming Messages, looks at their type and gives them to the `MessageHandler` specified for the specific type. Returns a `RejectionMessage` if no handler exists for the type of the incoming message.

### MessageDispatcherProvider
Short introduction of this class (description, constructor, necessary methods)

### SpringRequestHandlerResolver
Short introduction of this class (description, constructor, necessary methods)

## Model/Filter

### PreDispatchingFilter
Short introduction of this class (description, constructor, necessary methods)

Can be implemented for custom filtering of messages before they get handed to the `MessageDispatcher`.

### PreDispatchingFilterResult
Short introduction of this class (description, constructor, necessary methods)

## Model/Messages

### MessageHandler
Short introduction of this class (description, constructor, necessary methods)

Handles a specific subtype of InfomodelMessage and returns a `MessageResponse` for the handled Message.

### MessagePayload
Short introduction of this class (description, constructor, necessary methods)

### MessagePayloadImpl
Short introduction of this class (description, constructor, necessary methods)

## Model/Responses

### Base64EncodedFileBodyResponse
Short introduction of this class (description, constructor, necessary methods)

### BodyResponse
Short introduction of this class (description, constructor, necessary methods)

### ErrorResponse
Short introduction of this class (description, constructor, necessary methods)

## Components that can be implemented 

- A `RequestHandlerResolver` to find the right MessageHandlers for incoming Messages.

## Components that have to be implemented

- `MessageHandlers` for handling the different types of Infomodel messages.

## Examples

### Import a Configuration and provide it as a Spring Bean for autowiring

Create a class that can import a configuration file and provide the `ConfigurationModel`, `KeyStoreManager` and `Connector` as a bean for autowiring. An example is given below:

```java
@Configuration
public class ConfigProducer {
    private static final Logger LOGGER = LoggerFactory.getLogger(ConfigProducer.class);

    private final Serializer serializer;

    private ConfigurationContainer configurationContainer;
    private ClientProvider clientProvider;

    @Value("${configuration.path}")
    private String configPath;

    public ConfigProducer(final Serializer serializer) {
        this.serializer = serializer;
    }

    @PostConstruct
    public void init() {
        try {
            InputStream configurationStream = new ClassPathResource(configPath).getInputStream();
            String config = IOUtils.toString(configurationStream);
            configurationStream.close();
            LOGGER.info("Importing configuration from file");
            var configModel = serializer.deserialize(config, ConfigurationModel.class);
            var manager = new KeyStoreManager(configModel, "yourpassword".toCharArray(), "yourpassword".toCharArray(), "youralias");
            configurationContainer = new ConfigurationContainer(configModel, manager);
            clientProvider = new ClientProvider(configurationContainer);
            configurationContainer.setClientProvider(clientProvider);
            LOGGER.info("Imported existing configuration from file.");
        } catch (Exception e) {
            LOGGER.error(e.getMessage(), e);
        }
    }

    @Bean
    @ConditionalOnMissingBean
    public ConfigurationContainer getConfigContainer() {
        return configurationContainer;
    }

    @Bean
    @ConditionalOnMissingBean
    public ClientProvider getClientProvider() {
        return clientProvider;
    }
}
```

Create a configuration file containing a JsonLD String of the Configuration. The file can then be imported on start of the application. An example for such a configuration file is given below.

```json
{
  "@context" : {
    "ids" : "https://w3id.org/idsa/core/",
    "idsc" : "https://w3id.org/idsa/code/"
  },
  "@type" : "ids:ConfigurationModel",
  "@id" : "https://w3id.org/idsa/autogen/configurationModel/7672b568-7878-4f62-8032-5c73de969414",
  "ids:configurationModelLogLevel" : {
    "@id" : "idsc:MINIMAL_LOGGING"
  },
  "ids:connectorDeployMode" : {
    "@id" : "idsc:TEST_DEPLOYMENT"
  },
  "ids:connectorDescription" : {
    "@type" : "ids:BaseConnector",
    "@id" : "http://your/connector/id/uuid",
    "ids:outboundModelVersion" : "4.0.0",
    "ids:inboundModelVersion" : [ "4.0.0" ],
    "ids:securityProfile" : {
      "@id" : "idsc:BASE_CONNECTOR_SECURITY_PROFILE"
    },
    "ids:maintainer" : {
      "@id" : "https://example.com"
    },
    "ids:curator" : {
      "@id" : "https://example.com"
    }
  },
  "ids:trustStore" : {
    "@id" : "file://somefile/idstruststore"
  },
  "ids:connectorStatus" : {
    "@id" : "idsc:CONNECTOR_OFFLINE"
  },
  "ids:keyStore" : {
    "@id" : "file://somefile/idskeystore"
  }
}
```

The path to the configuration file can then be set in the `application.properties` file via `configuration.path = configfile.json`.

### Implement a TokenProvider & DapsPublicKeyProvider

Create an implementation of the `DapsTokenProvider` and `DapsPublicKeyProvider` interfaces. An example is given below.

```java
@Component
public class TokenProvider implements DapsTokenProvider, DapsPublicKeyProvider {

    private ConfigurationContainer container;
    private ClientProvider provider;

    @Value("${daps.key.url}")
    private String dapsKeyUrl;

    @Value("${daps.url}")
    private String dapsUrl;

    @Autowired
    public TokenProvider(ConfigurationContainer container, ClientProvider provider){
        this.container = container;
        this.provider = provider;
    }

    public DynamicAttributeToken getTokenJWS(){
        return new DynamicAttributeTokenBuilder()
                ._tokenFormat_(TokenFormat.JWT)
                ._tokenValue_(provideDapsToken())
                .build();
    }

    @Override
    public String provideDapsToken() {
        return TokenManagerService.acquireToken(container, provider, dapsUrl);
    }

    @Override
    public Key providePublicKey() {
       try {
            OkHttpClient client = provider.getClient();
            Request request = new Request.Builder()
                    .url(dapsKeyUrl)
                    .build();
            Response response = client.newCall(request).execute();
            String keySetJSON = response.body().string();
            JsonWebKeySet jsonWebKeySet = new JsonWebKeySet(keySetJSON);
            return jsonWebKeySet.getJsonWebKeys().get(0).getKey();
        }catch (Exception e){
            return null;
        }
    }

}
```

The `daps.url` and `daps.key.url` then can be set in the `application.properties` file.

```
daps.url = https://some-daps
daps.key.url = https://some-daps/.well-known/jwks.json
```

### Implement MessageHandlers for the MessageTypes you want your connector to support

A MessageHandler has to be definied for every MessageType you want your Connector to support. An example for a MessageHandler that is receiving a `RequestMessage` and echoing back its payload is given below.

```java
@Component
@SupportedMessageType(RequestMessageImpl.class)
public class RequestMessageHandler implements MessageHandler<RequestMessageImpl> {

    private final ConfigurationContainer container;
    private final TokenProvider provider;

    public RequestMessageHandler(ConfigurationContainer container, TokenProvider provider){
        this.container = container;
        this.provider = provider;
    }
    
    @Override
    public MessageResponse handleMessage(RequestMessageImpl requestMessage, MessagePayload messagePayload) throws MessageHandlingException {
        try {
            // Just return the received payload as plain string
            String receivedPayload = IOUtils.toString(messagePayload.getUnderlyingInputStream(), StandardCharsets.UTF_8.name());
            var message = new ResponseMessageBuilder()
                    ._securityToken_(provider.getTokenJWS())
                    ._correlationMessage_(requestMessage.getId())
                    ._issued_(Util.getGregorianNow())
                    ._issuerConnector_(container.getConnector().getId())
                    ._modelVersion_(container.getConnector().getOutboundModelVersion())
                    ._senderAgent_(container.getConnector().getId())
                    .build();
            return BodyResponse.create(message, receivedPayload);
        } catch (Exception e) {
            return ErrorResponse.withDefaultHeader(
                    RejectionReason.INTERNAL_RECIPIENT_ERROR,
                    e.getMessage(),
                    container.getConnector().getId(),
                    container.getConnector().getOutboundModelVersion()
                );
        }
    }
}
```

After following these steps you will have a simple IDS Connector, which can handle messages of Type `RequestMessage` that are sent to the `/api/ids/data` endpoint. 