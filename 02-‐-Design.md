# Use cases diagram
![hexagonal_architecture_diagrams-Use Cases Diagram drawio](https://github.com/gmartinez1985/hexagonal_architecture/assets/55528370/2975816c-1b19-4d2f-b8a3-320a7d78b7e9)

# Conceptual Diagram
![hexagonal_architecture_diagrams-Conceptual Diagram drawio (5)](https://github.com/gmartinez1985/hexagonal_architecture/assets/55528370/13c0d265-8ac5-4638-804b-4c248ea11120)

# State diagram
![hexagonal_architecture_diagrams-States Diagram drawio](https://github.com/gmartinez1985/hexagonal_architecture/assets/55528370/c5998d8d-607b-40d8-9e78-f63b9f61f7bb)

# Microservices architecture
The system can be decoupled in the following microservices:
1. **Incident Management Service:**
   - Creation, modification, status tracking, and deletion of incidents.
   - Assignment of incidents to Reviewers and Repairers.
   - Search and filtering functionalities for incidents based on various criteria.  

2. **User Service:**
   - User authentication, authorization, and user profile management.
   - Storage and retrieval of user-related data.  

3. **Client Service:**
   - Management of client-related information including contact details and addresses.
   - Association of clients with their respective incidents.

4. **Notification Service:**
   - Sending notifications to users based on system events (e.g., new incidents, assignment updates).
   
5. **Report Service:**
   - Generation and management of reports related to resolved incidents.

6. **Document Management Service:**
   - Uploading, storing, and retrieval of documents and attachments linked to incidents.

![hexagonal_architecture_diagrams-Microservices Diagram drawio](https://github.com/gmartinez1985/hexagonal_architecture/assets/55528370/ea3ef685-19db-4480-9e66-5f084d8701c1)

# Data model
## Incident Management Service
![hexagonal_architecture_diagrams-Class Diagram drawio](https://github.com/gmartinez1985/hexagonal_architecture/assets/55528370/1d5accfe-d6ee-41de-ab44-f981c6e4d661)
