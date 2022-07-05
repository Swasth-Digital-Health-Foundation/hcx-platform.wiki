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

