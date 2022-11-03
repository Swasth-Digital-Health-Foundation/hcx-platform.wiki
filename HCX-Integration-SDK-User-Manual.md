### **Introduction:**
The HCX Platform providing the REST API interface to integrate and access the platform. But, it requires knowledge of the API Specification, process to generate the authorization token, refresh the token and use it in each API etc,.

The HCX Integration SDK abstract most of these operations and make it simple for the participants to work with the HCX Platform.
### **About HCX Integration SDK:**
The SDK implemented using Java programming language and accessible as a jar file. The latest version of the SDK jar is available in github repository. We will soon publish it to maven central repository and provide the details.

The Javadocs also attached along with the release in github repository for the developers to understand the details about each function of the SDK.
### **How to use:**

Steps to add the dependency:

Step 1 : create a folder with name lib in your project.

Step 2: copy the hcx-integrator-sdk-1.0.0.jar file to lib folder.

Step 3 : add the dependency in the pom file.
```java                 
<dependency>
  <groupId>io.hcxprotocol</groupId>
  <artifactId>hcx-integrator-sdk</artifactid>
  <version>1.0.0</version>
  <scope>system</scope>
  <systempath>${basedir}/lib/integrator-sdk-1.0.0.jar</systempath>
</dependency>
```

The SDK expect configuration of the HCX Instance and the participant details to initialise and set the context to use it. The configuration can be given as a Java Map or JSON String. 

It expects the below details as configuration to set the context in the integration environment to use the APIs within the SDK.


|**Config Variable Name**|**Details**|
| :-: | :-: |
|protocolBasePath|Base Path of the HCX Instance to access Protocol APIs.|
|authBasePath|Base Path of the HCX Authentication Service to generate authorization tokens.|
|participantCode|The participant code of the integrator in the HCX participant registry.|
|username|The username of the integrator in the HCX instance.|
|password|The password of the integrator in the HCX instance.|
|encryptionPrivateKey|The private key of the integrator to use it for encryption.|
|igUrl|The HCX instance FHIR IG URL to access the FHIR bundles for validation.|

Please use the “init” static method from HCXIntegrator class by passing the configuration to set the context. The SDK won’t work as expected without calling this method with required configuration details. It throws an exception when we access the SDK without initializing it.

Below is the sample code snippet to initialise the SDK.

```java
//Define the configuration as a Java Map.
Map<String, Object> config = new HashMap<String, Object>();
config.put("protocolBasePath", "http://staging-hcx.swasth.app/api");
config.put("authBasePath", "http://staging-hcx.swasth.app/auth/realms/swasth-health-claim-exchange/protocol/openid-connect/token");
config.put("participantCode", "participant01");
config.put("username", "[participant01@gmail.com](mailto:participant01@gmail.com)");
config.put("password", "DF34sF@FDS9");
config.put("encryptionPrivateKey", "Mz-VPPyU4RlcuYv1IwIvzw");
config.put("igUrl", "https://ig.hcxprotocol.io/v0.7");

// Initialise the HCX Integrator SDK with configuration.
HCXIntegrator.init(config);
```

### **Processing An Incoming Request:**
The participant system implements the HCX Protocol API Specification. The incoming request payload from other participants via HCX instance will have the FHIR object. It requires validation, decryption and other steps top process it. Below is the SDK method which will help in executing these steps easily.

```java
//Processing an incoming request to extract the FHIR object.
HCXIncomingRequest.process(String jwePayload, Operations operation, Map<String, Object> output);
```

Please use the Javadocs to understand the input parameters and response from the method.

**Generating An Outgoing Request:**

The participant system generate a request payload and send it to other participants of the HCX instance. There are multiple steps involved in generating the final request payload using a FHIR object. The outgoing request payload generated in two scenarios. They are,

1. Initialising a new request for a workflow.
1. Responding to the incoming request.

Below are the SDK methods which will help in executing these steps easily.
```java
// Initialising a new request for a workflow
HCXOutgoingRequest.generate(String fhirPayload, Operations operation, String recipientCode, Map<String,Object> output);

// Responding to the incoming request
HCXOutgoingRequest.generate(String fhirPayload, Operations operation, String actionJwe, String onActionStatus, Map<String,Object> output);
```

Please use the Javadocs to understand the input parameters and response from the method.
