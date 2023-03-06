This page aims to provide an overview of how to use the ca-mortgage API. It explains Third Party Providers (TPP) the workflow of different use cases the standardized mortgage may support and which endpoints need to be implemented by the TPP to support a specific use case.

## Use Case I: New Mortgage

The first use case describes how customers choose between available mortgages and order a new one. To walk through this process the customer requests a list of available mortgages, provides information about the property and the applicant, requests financing and order, and at the end decides whether and which order the customer would like to fulfill. All these steps are guided by the TPP, which asks the customer to provide the required information and transmit provided data to the mortgage administrator (e.g. bank).

### New Mortgage – Overview
The following diagram provides a collection of the steps mentioned above.

### New Mortgage – Detailed Description
The next diagram provides a more detailed description of the workflow, including all API endpoints needed to provide the functionality (use case) of applying for a new mortgage. This diagram can be used to determine which endpoints need to be implemented by the TPP to provide this workflow.
![OverviewNewMortgage](https://user-images.githubusercontent.com/116151702/215802933-45e94a9d-ce20-4e84-8baf-a334b024fbfe.png)

### New Mortgage – Detailed Description
The next diagram provides a more detailed description of the workflow, including all API endpoints needed to provide the functionality (use case) of applying for a new mortgage. This diagram can be used to determine which endpoints need to be implemented by the TPP to provide this workflow.
![Mortgages-NewMortgage](https://user-images.githubusercontent.com/116151702/223057137-f03f8112-53db-4cf9-bfe4-c995a204b351.png)  

A TPP, which wants to provide the functionality of new mortgages, must implement the following endpoint:
* [GET]  /mortgages/products
* [GET]  /mortgages/products/{productId}/conditions
* [GET]  /mortgages/applications/required-information
* [POST] /mortgages/applications
* [PUT]  /mortgages/applications/{applicationId}
* [POST] /mortgages/applications/{applicationId}/documents
* [GET]  /mortgages/applications/{applicationId}/status
* [POST] /mortgages/applications/{applicationId}/financing-requests
* [GET]  /mortgages/applications/{applicationId}/financing-requests/{financingRequestId}
* [GET]  /mortgages/applications/{applicationId}/financing-requests/{financingRequestId}/required-information
* [POST] /mortgages/applications/{applicationId}/financing-requests/{financingRequestId}/offers
* [GET]  /mortgages/offers/{offerId}/document

## Use Case II: Show Mortgage and Extend
The second use case describes how to extend an existing mortgage. In this case, the customer has to select an existing mortgage, update its information, and request a prolonging offer. The TTP coordinates all requests between the customer and the mortgage administrator (e.g. bank) as follows.

### Show Mortgage and Extend – Detailed Description
The next diagram provides a more detailed description of the workflow to extend the mortgage. The following diagram can be used to determine which endpoints need to be implemented by the TPP to provide this workflow.
![Mortgages-ShowMortgagesAndExtend](https://user-images.githubusercontent.com/116151702/223057267-7788879c-72a4-49ee-8d1b-e93a7feb8347.png)

A TPP, which wants to provide the functionality of new mortgages, must implement the following endpoint:
* [GET]   /mortgages
* [GET]   /mortgages/products
* [GET]   /mortgages/products/{productId}/conditions
* [GET]   /mortgages/applications/{applicationId}
* [PUT]   /mortgages/applications/{applicationId}
* [POST] /mortgages/applications/{applicationId}/documents
* [GET]   /mortgages/applications/{applicationId}/status
* [GET]   /mortgages/{mortgageId}/offers
* [GET]   /mortgages/{mortgageId}/offers/{offerId}
* [POST] /mortgages/orders
* [GET]   /mortgages/offers/{offerId}/document
