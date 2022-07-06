
# Integration details for HCX Sandbox 


### Context

The main objective of this document is to provide a guideline to the integrators on how to onboard and integrate with Swasth's Sandbox HCX environment. 

This document is prepared considering only the below integrators or participants of the HCX Gateway.
* Provider
* Payer 

### Background 

HCX is envisioned for data exchange between healthcare providers and insurance providers (referred to as payers).

![image](https://user-images.githubusercontent.com/12830545/169534465-726a57e3-ac58-43a5-abf3-df36a97e746f.png)

The detailed background for HCX can be found [here](https://docs.hcxprotocol.io/)


### Overall sandbox functionality

1. A participant (provider or payer) system can register with the HCX by following the onboarding process. In the current phase, this is a manual step.
2. Once registered, the participant will get access to the HCX Protocol APIs. 
3. The participant should generate an access token using a username and password to use the HCX Protocol APIs.
4. The provider (system) will have the access to execute the below business flows.
    - Raise a cashless claim's **Coverage Eligibility Check** with the Payer (system) through the HCX Gateway.
    - Submitting the **Pre-auth and Claim** request to the Payer (system).
    - Acknowledging the **Payment notification** request from the Payer (system).
    - Initiating or responding to the **Communication** request.
    - Fetch the Claim **Status** at any stage of the Claim cycle (from the HCX or Payer).
5. The Payer (system) will have the access to execute the below business flows.
    - Respond to a cashless claim's **Coverage Eligibility Check** request from the provider (system).
    - Respond to the **Pre-auth and Claim** request from the provider (system).
    - Send a **Payment Notification** request to the provider (system).
    - Initiating or responding to the **Communication** request.

### Prerequisites

* Please ensure that you have read the [Tech](https://docs.hcxprotocol.io/hcx-technical-specifications) and [Domain](https://docs.hcxprotocol.io/hcx-domain-specifications) Specifications before starting the integration.
* Familiar with [OpenAPI 3.0](https://spec.openapis.org/oas/v3.0.0)
* Know what [FHIR](https://swasth-digital-health-foundation.github.io/standards/output/index.html) is and how to create FHIR objects for the API calls. 
* Familiar with [Postman](https://www.postman.com) as an API testing tool. 


Please understand and follow the below steps to onboard and integrate with Swasth's HCX Sandbox Environment.


1. [Onboarding to Sandbox](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Onboarding-onto-HCX-Sandbox)
2. [Key flows](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Key-Integration-Flows)
    - [As a provider](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Key-Integration-Flows#as-a-provider) 
    - [As a payer](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Key-Integration-Flows#as-a-payer)
    - _As an HIU/ISNP - TBD_
    - [Important APIs](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Key-Integration-Flows#important-apis)
3. _Typical integration architecture - TBD_
4. [Managing payloads](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Managing-payloads)
    - [Processing incoming payloads](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Managing-payloads#processing-incoming-payloads) (Key steps to perform when an encrypted payload is received)
    - [Formulating outgoing payloads](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Managing-payloads#formulating-outgoing-payloads) (Key steps to create and send the callback response to an incoming call)
5. [Testing the integration](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Testing-the-integration)
    - [Standalone testing using postman collection(s)](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Testing-the-integration#standalone-testing-using-postman-collections)
    - [Testing Incoming APIs](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Testing-the-integration#testing-incoming-apis)
        - [Testing via HCX Sandbox](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Testing-the-integration#testing-via-hcx-sandbox)
            - [With mock counterparty](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Testing-the-integration#with-mock-counterparty)
            - [With actual counterparty](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Testing-the-integration#with-actual-counterparty)
    - [Testing outgoing APIs](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Testing-the-integration#testing-outgoing-apis)
        - [Testing via HCX sandbox](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Testing-the-integration#testing-via-hcx-sandbox-1)
            - [With mock counterparty](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Testing-the-integration#with-mock-counterparty-1)
            - [With actual counterparty](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration---Testing-the-integration#with-actual-counterparty-1)
6. [Resources](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration-Resources)
    - [Tools](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration-Resources#tools) (JWE library, FHIR resources etc.)
    - [Seeking help](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration-Resources#seeking-help) (Issue resolution)

