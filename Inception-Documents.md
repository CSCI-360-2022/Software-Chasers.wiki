## Vision
## Domain model
[domainModel360.pdf](https://github.com/CSCI-360-2022/Software-Chasers/files/9531151/domainModel360.pdf)

![Domain Model](https://i.imgur.com/mnafWoH.jpg)
## Brief Use Case
| **Use Case Section**                    | **Comment**                                                                     |
|-----------------------------------------|---------------------------------------------------------------------------------|
| **Use Case Name**                       | Purchasing A Ticket                                                             |
| **Scope**                               | A logged-in user purchase a ticket on the system.                               |
| **Level**                               | User-goal - the ability to purchase a ticket.                                  |
| **Primary Actor**                       | A user wishing to purchase a ticket.                                            |
| **Stakeholders and Interests**          | A person wishing to purchase a ticket from the system.                          |
| **Preconditions**                       | A user must be logged-in.                                                     |
| **Success Guarantee**                   | A user must be logged in and use a valid credit card.                         |
| **Main Success Scenario**               | A user must be logged in, navigate to purchase, and use a valid credit card.                |
| **Extensions**                          | If a user isn't logged in, the system requests for them to log in. If the credit card is invalid, the request to purchase is denied.                            |
| **Special Requirements**                | A purchase event sends a request to verify a purchase within the system.                              |
| **Technology and Data Variations List** | A user inputs the click of a button to verify they wish to purchase. Data includes credit card information (dates, credit card numbers, names, and cvv code). |
| **Frequency of Occurrence**             | Every instance that a user finds a ticket they wish to purchase.                |
| **Miscellaneous**                       | Whether or not a user should be able to purchase multiple tickets at once and research needs to be done to decide on whether or not the credit card information saves (with approval).                                                               |

| **Use Case Section**                    | **Comment**                                                                     |
|-----------------------------------------|---------------------------------------------------------------------------------|
| **Use Case Name**                       | Searching for a Ticket                                                           |
| **Scope**                               | A logged-in user purchase a ticket on the system.                               |
| **Level**                               | User-goal (the ability to purchase a ticket)                                   |
| **Primary Actor**                       | A user wishing to purchase a ticket.                                            |
| **Stakeholders and Interests**          | A person wishing to purchase a ticket from the system.                          |
| **Preconditions**                       | The user must be logged-in.                                                     |
| **Success Guarantee**                   | The user must be logged in and use a valid credit card.                         |
| **Main Success Scenario**               | **A typical, unconditional happy path scenario of success????**                 |
| **Extensions**                          | **Alternate scenarios of success or failure?????**                              |
| **Special Requirements**                | **Related non-functional requirements?????**                                    |
| **Technology and Data Variations List** | **Varying I/O methods and data formats (perhaps credit card information)?????** |
| **Frequency of Occurrence**             | Every instance that a user finds a ticket they wish to purchase.                |
| **Miscellaneous**                       | **Open Issues**                                                                 |
## Supplemental Specifications
## Glossary
