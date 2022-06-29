### Key Integration Flows 

### As a Provider

1. Once onboarded, use the **Check Coverage Eligibility API** to check the coverage eligibility of the patient (`/coverageeligibility/check`). Receive a response from the payer by providing `/coverageeligibility/on_check` callback API.
2. Post eligibility check, you can pre-authorize the claim by calling the **Pre-auth API** (`/preauth/submit`). Receive a response from the payer by providing the `/preauth/on_submit` callback API.
3. You can submit the actual claim by calling the **Claim API**. (`/claim/submit`). Receive a response from the payer by providing the `/claim/on_submit` callback API.
4. Receive payment notification from the payer and acknowledge the same using the `/paymentnotice/on_request` callback API.

![image](https://user-images.githubusercontent.com/12830545/169534714-2b226d01-5565-44ef-bf45-e3b4d71ac84a.png)

Sample Postman collection to do these above calls is present in the Appendix Section


### As a Payer

1. Once onboarded, you will start receiving eligibility check requests from the provider. You can respond them using the `/coverageeligibility/on_check` callback API.
2. Respond to the Pre-auth requests from the provider using the `/preauth/on_submit` callback API.
3. Respond to the Claim requests from the provider using the `/claim/on_submit` callback API.
4. Once payment is processed, you can send a payment notification to the provider using the **Payment Notification API** (`/paymentnotice/request`). You can receive the provider's response using (`/paymentnotice/on_request`) API.  


![image](https://user-images.githubusercontent.com/12830545/169534770-bae0b0f8-6d24-4a6e-b72e-4a1a72ccf4a8.png)

Sample Postman collection to do these above calls is present in the Appendix Section

### Important APIs
Below are the key Business APIs of the HCX Gateway.
| API                                                                                                                                            	| Details                                                                                                                                                                                               	|
|------------------------------------------------------------------------------------------------------------------------------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| [Check Eligibility](https://docs.hcxprotocol.io/hcx-technical-specifications/open-protocol/key-components-building-blocks/api-structure)       	| This API is called by the provider to the payer to check the eligibility of the patient as per the policy.                                                                                            	|
| [PreAuth](https://docs.hcxprotocol.io/hcx-technical-specifications/open-protocol/key-components-building-blocks/api-structure#preauth-submit)  	| This API is called by the provider to do a pre-authorization of the claim.                                                                                                                            	|
| [Claim](https://docs.hcxprotocol.io/hcx-technical-specifications/open-protocol/key-components-building-blocks/api-structure#claim-submit)      	| This API is called by the provider to the payer to do an actual Claim submission as per the expenses incurred. Ideally, the Claim should be linked with the Preauth and Check Eligibility calls done. 	|
| [Payment](https://docs.swasth.app/v0.7-draft/hcx-technical-specifications/open-protocol/key-components-building-blocks/api-structure#payments) 	| This is a payment notification API which is done by the payer to the provider notifying them that the payment is done.                                                                                	|
| [Status API](https://docs.hcxprotocol.io/hcx-technical-specifications/open-protocol/key-components-building-blocks/api-structure#hcx-status)   	| This API is useful for knowing the Status of the API call.                                                                                                                                            	|
| [Registry Search API](https://docs.hcxprotocol.io/hcx-technical-specifications/open-protocol/registries)                                       	| This API is useful in finding a registered user in HCX.                                                                                                                                               	|


### Managing Payload: Parsing and creating the Payload for HCX APIs

To ensure that sensitive information in the actual domain objects is not accessible even to the HCX, the protocol requires the payload defined by the domain data specifications to be encrypted using a separate asymmetric encryption key of the final recipient established at the time of participant onboarding into the registry. API then carries the encrypted value of the payload. The payload encryption is expected to be performed using JSON web encryption[ RFC7516](https://datatracker.ietf.org/doc/html/rfc7516) as per the algorithm and enclosed values fixed in the **protected headers** section above. At this point in time, no unprotected headers are envisioned in the HCX protocol. We also do not envision multiple recipient delivery in the current version of the HCX protocol.

More information about payload encryption/decryption is available in the [Message Security](https://docs.swasth.app/hcx-specifications/hcx-technical-specifications/open-protocol/data-security-and-privacy/message-security-and-integrity) section in the specifications. 

The Payors/Providers system needs to perform the following steps when a payload is received. HCX team has also developed a Mock Payer/Provider system which also performs the same steps as given below:

#### Key steps to perform when an encrypted payload is received

1. Ensure Request and Response structure for APIs will follow HCX Specifications as done in [HCX APIs](https://raw.githubusercontent.com/Swasth-Digital-Health-Foundation/hcx-specs/v0.7/API%20Definitions/openapi_hcx.yaml).
2. Authenticate the API caller (HCX) validity using the bearer token in the HTTP request.
3. Decode the header in the payload and do HCX Protocol Header validation as per the document [Protocol Errors](https://docs.hcxprotocol.io/hcx-technical-specifications/open-protocol/key-components-building-blocks/error-descriptions)
4. Verify signature and Decrypt the payload using your private key (as the sender is expected to encrypt the payload using your public key). You can use your respective tech stack libraries for JWE to perform this step. 
5. Perform schema validations for the decrypted ciphertext which contains FHIR Object in JSON format as per [Swasth FHIR](https://swasth-digital-health-foundation.github.io/standards/output/index.html) implementation.
6. Validate the FHIR object(JSON) for Business validations.
7. Create the acknowledgement response to be sent back to HCX. Schema for response can be found [here](https://raw.githubusercontent.com/Swasth-Digital-Health-Foundation/hcx-specs/v0.7/API%20Definitions/openapi_hcx.yaml) \
Following operations will be performed to form the response body for the API call received:
    1. timestamp is generated while sending the response
    2. correlation_id and api_call_id are extracted from the payload after decoding the header from the payload

**Sample Success Response:**
```JSON
{
  "timestamp": "2022-02-11T09:43:35.156+0000",
  "correlation_id": "1661b567-ebdf-491f-a29b-f49ab1c0a09c",
  "api_call_id": "8fa9a8bc-aab4-4260-927d-0186456bfd9a"
}
```

8. Perform the business logic with the FHIR object received in the incoming request payload. This step would be specific to your platform and may require mapping incoming FHIR payload attributes to your internal data structure. Receive the final response from your internal system and use the steps below to send the corresponding callback response to the sender of the request. 
9. Create the encrypted payload for on action call to be sent to the sender as detailed in the next section.
10. API request body for on_action can be one of the following schemas (depending on the nature of the response):
    3. #/components/schemas/JWEPayload
    4. #/components/schemas/ProtocolResponse
        1. Refer to [HCX API specficications](https://raw.githubusercontent.com/Swasth-Digital-Health-Foundation/hcx-specs/v0.7/API%20Definitions/openapi_hcx.yaml) for more details on the schema.

#### Key steps to create and send the callback response to an incoming call

A Request body for on_action calls needs to be created. Creating the HCX Protocol headers for response would need a few details from the protocol header of the incoming request, hence please ensure that it was preserved. The following steps need to be performed to create the payload for the callback response:

1. Update sender id with your id.
2. Update the recipient id with the id of the sender of the incoming request.
3. Assign a unique id (uuid) to x-hcx-api_call_id.
4. Copy correlation id from the incoming request header. 
5. x-hcx-status shall be one of `response.complete`, `response.error`, `response.partial` or `response.redirect`.
    1. In the case of `response.complete` and `response.partial` the request body will follow the below schema 
        - `#/components/schemas/JWEPayload` schema
    2. In case of `response.error`, the request body will follow one of the below schemas
        - `#/components/schemas/JWEPayload` for errors related to the payload during business evaluation (after successful decryption)
        - `#/components/schemas/ProtocolResponse` which will have error details in it. This schema will be used for Protocol Header related errors and unable to access the ciphertext due to any reasons.
    3. In case of `response.redirect`, the request body will follow the below schema
        - `#/components/schemas/ProtocolResponse`
        - Also a `redirect_to` header will be added to the protocol header
6. Payload for the request body for the callback (`on_check/on_submit`) will be a sample FHIR object as per the specifications. Eg. if `coverageeligibility/check` call has been made with payload as `CoverageEligibilityRequest` document then the response should have the  `CoverageEligibilityResponse` document in the `coverageeligibility/on_check` call to the HCX > Provider
7. Encrypted and sign the response data and protocol headers with Recipient's Public Key which can be accessed using HCX Registry APIs.
8. A new JWE payload is created with the headers and payload created in the previous steps.
9. If not already available, create the Bearer token using your Username and Password shared during the onboarding process. Below is the curl snippet for token generation.
```shell
curl --location --request POST 'https://staging-hcx.swasth.app/auth/realms/swasth-health-claim-exchange/protocol/openid-connect/token' \
--header 'content-type: application/x-www-form-urlencoded' \
--data-urlencode 'client_id=registry-frontend' \
--data-urlencode 'username=<REGISTERED_EMAIL>' \
--data-urlencode 'password=<PASSWORD>' \
--data-urlencode 'grant_type=password'
```
10. Post the callback to the HCX using the Bearer token and payload.


### Testing the integration

Below are the general guidelines to construct the request body and make an API call.

* Examples of how to do the calls are in the sample postman collection in the Appendix Section.
* Ascertain recipient detail, get the public key from the registry.
* Create corresponding FHIR payload. For testing HCX API integrations, you can choose to use dummy payloads.
* Create relevant protocol headers.
* Use JWEHelper (or your own code) to generate encrypted/encoded payload.


### Sandbox Environment Details

Base Path for the Sandbox Environment: https://staging-hcx.swasth.app/api/v1

Below are the HCX Protocol API details. These APIs use the `HTTP Post` method:

| Scenario                   	| Request                                                         	| Callback                                                           	|
|----------------------------	|-----------------------------------------------------------------	|--------------------------------------------------------------------	|
| Check Coverage Eligibility 	| https://staging-hcx.swasth.app/api/v1/coverageeligibility/check 	| https://staging-hcx.swasth.app/api/v1/coverageeligibility/on_check 	|
| Pre-Auth                   	| https://staging-hcx.swasth.app/api/v1/preauth/submit            	| https://staging-hcx.swasth.app/api/v1/preauth/on_submit            	|
| Claim                      	| https://staging-hcx.swasth.app/api/v1/claim/submit              	| https://staging-hcx.swasth.app/api/v1/claim/on_submit              	|
| Payment Notification       	| https://staging-hcx.swasth.app/api/v1/paymentnotice/request     	| https://staging-hcx.swasth.app/api/v1/paymentnotice/on_request     	|
| Claim Status               	| https://staging-hcx.swasth.app/api/v1/hcx/status                	| https://staging-hcx.swasth.app/api/v1/hcx/on_status

### Resolving Issues

1. Key Protocol Errors and their meaning.

Please find the table stating the range of error codes and their meanings in the attached document. [Error codes](https://docs.google.com/document/d/1737Ykj6VhXdzRYXCBg9UcOlpSudHRjQBBHwRaEQMIZI/edit#)

2. Reporting an issue for more help - Please use [GitHub Issues](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/issues) on this repository to report the integration issues.

## Tools to help

1. Helper Library in Java for Payload creation
The [JWE Helper Library](https://github.com/Swasth-Digital-Health-Foundation/jwe-helper) is available on the Swasth GitHub repository to create the JWE encrypted payload to be sent to HCX Protocol APIs.
2. Sample Postman collection
    - [For Provider](https://www.getpostman.com/collections/8b753e87dee7ab82b99b)
    - [For Payer](https://www.getpostman.com/collections/ee632a423856a5434e1a)

3. Sample FHIR Object - _WIP_ \
    The HCX Domain specifications group is working on creating the FHIR object. The sample FHIR objects are committed and available at [GitHub](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/tree/sprint-14/demo-app/sample%20FHIR).