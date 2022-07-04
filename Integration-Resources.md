## Resources

### Tools

#### [JWE Helper Library](https://github.com/Swasth-Digital-Health-Foundation/jwe-helper)
The JWE Helper Library is helpful to create the JWE encrypted payload for the Protocol APIs. It is built using JAVA Programming Language. The source code is available at [Swasth GitHub Repository]((https://github.com/Swasth-Digital-Health-Foundation/jwe-helper)).

#### Postman Collection
Using Postman Client Tool, we created the collection for the Provider and Payer. Please use the below links to download and import them onto your machine.

1. [For Provider](https://www.getpostman.com/collections/8b753e87dee7ab82b99b)
2. [For Payer](https://www.getpostman.com/collections/ee632a423856a5434e1a)

#### _Sample FHIR Object - WIP_
The HCX Domain specifications group is working on creating the FHIR object. The sample FHIR objects are committed and available at [GitHub](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/tree/sprint-14/demo-app/sample%20FHIR).

### Seeking help
We defined the error codes for all the possible scenarios where there is a chance to have an error condition. The Protocol API(s) will return one of the error codes in case of the request failure. Please use the below details to understand them.

1. [Key Protocol Errors and their meaning](https://docs.google.com/document/d/1737Ykj6VhXdzRYXCBg9UcOlpSudHRjQBBHwRaEQMIZI/edit#)
    - The document linked with this section has the table stating the range of error codes and their meanings. Please use it to understand the API response and make the required changes to fix the issue.

2. [Reporting Issues](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/issues)
    - There is a chance that some of the details of the issue are not explained in our documentation or you might find an issue which is important for the community to understand and fix. So, please use [GitHub Issues](https://github.com/Swasth-Digital-Health-Foundation/hcx-platform/issues) on this repository to report the integration issues.