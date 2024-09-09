## 1️⃣ Requirements Table

As a theory base, I have structured the requirements based on 3 criteria: business, user and system requirements. All of those 3 types are a part of the requirements pyramid which illustrates the hierarchy of requirements in a project, starting from the most high-level to the most detailed. At the top are the business requirements, which define the goals of the system from a business perspective, focusing on value and outcomes (in our case - reducing administrative overhead for our vet). Below them are the user requirements, which showcase what end-users (pet owners) need the system to do (for instance - book appointments online). At the base are the system requirements, which are the most detailed and technical, dictating how the system should function. These can be further divided into functional requirements (specific features like authentication) and non-functional requirements (qualities like performance and security).

Below is a detailed list of the requirements for the PawPortal app, categorized by type and prioritized using the MoSCoW method.

| **Reference Number** | **Description** | **Requirements Level** | **MoSCoW Priority** |
|----------------------|-----------------|------------------------|---------------------|
| B-001 | The application will reduce administrative overhead for the vet. | Business Requirement | 🟥 Must have |
| B-002 | The application will increase the efficiency of booking appointments. | Business Requirement | 🟥 Must have |
| B-003 | The application will maintain or improve customer satisfaction. | Business Requirement | 🟧 Should have |
| B-004 | The application will support payment processing to reduce transaction time. | Business Requirement | 🟨 Could have |
| U-001 | Book, reschedule, and cancel appointments online (pet owner side). | User Requirement | 🟥 Must have |
| U-002 | Record, update and retrieve pets’ medical records and diagnosis reports. | User Requirement | 🟥 Must have |
| U-003 | Receive automatic reminders about upcoming appointments. | User Requirement | 🟨 Could have |
| U-004 | Easily enter and retrieve pet diagnosis and treatment data (veterinarian side). | User Requirement | 🟥 Must have |
| S-001 | The PawPortal shall implement user authentication for accessing pet records. | System Requirement | 🟥 Must have |
| S-002 | The PawPortal shall have a calendar view for appointment management for both users and the vet. | System Requirement | 🟧 Should have |
| S-003 | The PawPortal shall develop a secure payment gateway integration for processing transactions. | System Requirement | 🟨 Could have |
| S-004 | The PawPortal shall support multi-pet management per owner account. | System Requirement | 🟥 Must have |
| S-005 | The PawPortal shall send SMS/email/within the app reminders for appointments. | System Requirement | 🟨 Could have |
| S-006 | The PawPortal shall store medical records in a searchable, secure format. | System Requirement | 🟥 Must have |
| S-007 | The PawPortal shall allow users to export medical records and/or diagnosis in PDF format. | System Requirement | 🟧 Should have |
| S-008 | The system shall back up data daily to prevent loss. | Non-Functional System Requirement | 🟨 Could have |
| S-009 | The system shall ensure data privacy and comply with relevant health data protection regulations. | Non-Functional System Requirement | 🟥 Must have |
| S-010 | The system response time should not exceed 600ms for any request. | Non-Functional System Requirement | 🟧 Should have |
| S-011 | The system shall support scalability to handle an increasing number of users and data volume. | Non-Functional System Requirement | 🟨 Could have |

### ➡️ Priority Legend:
- 🟥 **Must have**: Essential features that the project cannot go live without.
- 🟧 **Should have**: Important features but not mandatory for initial launch.
- 🟨 **Could have**: Nice-to-have features, added if time allows.

---

## 2️⃣ Use Case Diagram (UCD)

A **Use Case Diagram (UCD)** is a visual representation that outlines how different users (actors) interact with the system. It identifies the main functions (use cases) the system should support and how these are related to the users and the system boundaries. UCDs are commonly used to ensure that all functional requirements of the system are captured.

### ➡️ Main Attributes of a UCD:

1. **System Boundary**:
   - The system boundary defines the scope of the system, indicating what is included and excluded. It visually separates the system from external entities and other systems that interact with it. It includes the name of the system on the top.
   
2. **Actors**:
   - **Actors** are external entities that interact with the system, such as users or other systems. They can be:
     - **Primary Actors**: Pet owners, veterinarians (people who use the system directly) and are usually represented on the left side of the system boundry.
     - **Secondary Actors**: Payment gateways, external systems (systems interacting with the app) and are usually represented on the right side of the system boundry.
   
3. **Use Cases**:
   - **Use Cases** represent specific tasks or functions the system must perform to meet user needs. Examples include:
     - **Book Appointments**: Allows pet owners to schedule or reschedule appointments.
     - **Manage Medical Records**: Veterinarians record and access pet medical data.
     - **Process Payments**: Handle payments for services within the app.
   
4. **Relationships**:
   - **Relationships** are the connections between actors and use cases. They show how actors interact with the system or communicate with each other. For example:
     - **Association** represents the interaction between an actor and a use case. It shows that the actor participates in the use case.
     - **Include** - a use case includes the behavior of another use case. This is used when a use case must always perform another use case as part of its workflow.
     - **Extend** - A use case extends another use case, meaning it adds additional behavior to a base use case under certain conditions. This is often optional or conditional behavior.
     - **Generalization** represents an inheritance relationship between actors or use cases, where one actor or use case is a specialized version of another.

### ➡️ UCD for PawPortal
![VET CASE ucd](https://github.com/user-attachments/assets/5029f38e-28cc-4d4e-8dbb-d940d26d12de)