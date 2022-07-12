### Overview

This is an Open-source implementation of the HCX Specifications. Health Claims Data Exchange (HCX) is an ambitious open source project that aims to define interoperable protocol specifications to enable a multi-party exchange of health claims information.

This repository has the micro-services implementation to support the HCX Specifications. Below are the details of the micro-services we have with this repository.

| Micro-Service | Details                                                                                                                                                                                                                                                      | Tech Stack               |
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|
| api-gateway   | The api-gateway helps in request throttling based on configuration, and common request validations before forwarding the request to core micro-services.                                                                                                     | Java, Spring             |
| hcx-api       |  This is a light-weight HTTP REST API micro-service implemented using SprintBoot. The implementation uses the HCX API Specifications. It does the API specific request validation and send the request to pipeline jobs for further asynchronous processing. | Java, Spring, SpringBoot |
| pipeline-jobs | The pipeline-jobs have the implementation of asynchronous nature as per HCX Specification. These jobs handle sending the request to recipient and capturing the response and sending it back to original sender. Retrying the request on failures etc,.      | Java, Apache Flink       |


### Reference links:
- [HCX Specifications](https://docs.hcxprotocol.io)
- API Docs
    - [Protocol APIs](https://docs.hcxprotocol.io/hcx-technical-specifications/open-protocol/key-components-building-blocks/api-structure)
    - [Registries](https://docs.hcxprotocol.io/hcx-technical-specifications/open-protocol/registries)
- [Issues](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/issues)
- [FHIR IG](https://swasth-digital-health-foundation.github.io/standards/output/index.html)
<Provide a list of document categories that are available in the wiki>

### _Tech design and implementation documents - WIP_
```
Work in progress. We will update this section soon...
```
### How an integrator can integrate with a running HCX sandbox

An integrator to join with HCX should first test and validate their HCX Spec implementation using HCX Sandbox environment. Below are the details to integrate with a running HCX sandbox.
- A running environment with required API implementation from HCX Specification for the Integrator.
- On boarding onto HCX Sandbox.
- Test and validate the integration.

This section is targeted to the integrators like Hospitals, clinics, and nursing homes etc, which are health care **Providers** and Insurance companies, TPAs & State Govts etc, which are **Payors**.
- [Integration details for HCX Sandbox](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/wiki/Integration-details-for-HCX-Sandbox)
