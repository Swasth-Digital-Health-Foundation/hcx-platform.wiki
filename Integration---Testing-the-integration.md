
## Testing the integration

There are multiple ways to test and validate the integration with Swasth's HCX Sandbox environment. As per the HCX Specification, the integration system should expose the Protocol APIs to get the response for a request. So, the integration system should handle the incoming APIs and process the request and generate the response payload and call outgoing APIs.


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


### Testing Incoming APIs
The integration system should enable the APIs as per the HCX Specification to get the callbacks (responses). It should be able to understand and handle all the possible requests from the incoming APIs. The below sections will be helpful to test and validate Incoming APIs.

#### Standalone testing using Postman Collection(s)
The Postman Collection with standard request payload is available for [Payor and Provider](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration-Resources#postman-collection) use cases. Please use these Postman collections to test and validate the integration. Please update the below before accessing the request from Postman client.

- `host` - Please use the Sandbox environment base path in the environment variable to access the APIs.
- `Authorization` - Please use the [Token Generate API](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Onboarding-onto-HCX-Sandbox#how-to-generate-an-access-token) to generate the access token and update it in Postman Client.

#### Testing via HCX Sandbox
The above section has the Sandbox environment details. Please use them to test the integration with HCX Sandbox. There are two ways to test and validate the integration.
##### _With mock counterparty - WIP_

##### _With actual counterparty - WIP_

### Testing outgoing APIs and response callbacks
The integration system should test and validate the request payload created to use for outgoing APIs. The below sections will help to check the same.

#### Testing via HCX sandbox
The above section has the Sandbox environment details. Please use them to test the integration with HCX Sandbox. There are two ways to test and validate the integration.
##### _With mock counterparty - WIP_

##### _With actual counterparty - WIP_

