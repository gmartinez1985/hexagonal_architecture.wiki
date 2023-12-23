# Introduction
This system tries to represent a secured REST API of a basic version of a system to manage users incidences.

# Technical requirements
There will be the follwing types of users: 
* _Reporter_: Te creators of the incidence tickets.
* _Reviewer_: Once a ticket has been created, they take decissions over them, and then they assign them to a _Repairer_.
* _Repairer_: Once they have assigned incidences, the only thing they can do is to mark them as solved indicating the amount of time (in minutes) spent on them.
* _Admin_: They can cancel and delete incidences, and create reports for solved incidences.

The system has the following characteristics:
* _Reporters_ must be able to create new incidences. An incidence must have a header (with no more than 100 characters) and a description (with no more than 5000 characters), an affected client, and a severity (low, medium, high). Optionally it can contain an unique attachment file in .rar or .zip format (no bigger than 5MB). 
* Client's data is composed by its personal documentation identifier, name, last name, email, phone cellular number in international format, and address data. The address data is composed by one field to indicate the address and a secondary field to add optional data about the address (both of them with no more than 100 characters), and the postal code (5 digits).
* To assign a client to an incidence, it must exist on the system. _Reporters_ can create them, remove them, and edit any of his/her data except the personal documentation identifier. 
* _Reviewers_ must be able to check the newly created incidences to decide if they are well documented or not. They can approve them, reject them, or ask to its _Reporter_ owner to add more info and/or correct some fields (the incidence is considered incompleted on this case). The only editable fields are: header, description and the attachment.
* Rejected incidences are automatically considered cancelled after 24 hours.
* When requested by a _Reviewer_, the _Reporter_ owner of an incompleted incidence is the only one who can modify the aforementioned fields. After each modification, the version of the incidence must be automatically increased. The initial version of a request is 1.
* When any _Reviewer_ checks an incidence, it has to be recorded its decission, and if it is rejected or considered incomplete it has also to be recorded the reason(s) (with no more than 500 characters).
* Only for the accepted incidences, _Reviewers_ can assign them to a _Repairer_. An incidence can only be assigned to a _Repairer_, but a _Repairer_ can have assigned any number of incidences.
* When a _Repairer_ considers the incidence has been solved, they can mark them as solved indicating the amount of time (in minutes) spent on it, and the finishing date.
* The revision process of an incidence can be repeated up to 100 iterations.
* Everybody must be able to look for existing incidences by: current status, creation date (the exact date of between a range), creator, assigned user, and type. The response must be paginated with a default size of 5 results per request. 
* Everybody must be able to look for existing issues by its unique identifier.
* In both types of search operations, _Reporters_ must only be able to find the ones created by them, _Repairers_ only the ones assigned to them, while _Reviewers_ and _Admins_ all of them.
* It must be allowed to download the attachment of an incidence, but considering also the limitations on the previous point.
* Only the _Admins_ can delete incidences by its unique identifier.
* Only the _Admins_ can cancel any incidence. The only ones that can't be cancelled are the ones that have already been solved (or are already cancelled).
* _Admins_ can create reports with the solved incidences. Once an incidence is on a report, it can't be included in any other report.
* Reports are a list of solved incidences with the total amount of time invested on them, and when it was generated.
* The system can handdle in parallel up to 10 incidences. The new incoming ones must remain on an iddle state until an old one is marked as solved or rejected. 
* All the actions over an incidence must be audited, including who and when.
* The 4 type of users belong to a company (which can be the same or different for each one). 
* The information of a company contains its name (no more than 50 characters) and a description (no more than 500 characters).
* The information of all the types of users contains their name, last name, username, and email (no more than 50 characters each field).
* The REST API must be secured and each operation must only be available to the users with permissions to use them.

The system must send emails to its users acording with the following criteria:
* When a _Reporter_ creates a new incidence, all the _Reviewers_ must be informed. If the new incoming incidence is put on an iddle state, this notificacion has to be sent as soon as it leaves this state (unless it is cancelled). 
* When a _Reviewer_ takes a decission over an incidence, its _Reported_ ownder must be informed.
* Every time a _Reporter_ updates anything on an inconplete incidence, the _Reviewer_ reviewing it must be informed.
* When a _Reviewer_ assigns a incidence to a _Repairer_, the _Repairer_ must be informed.
* When a _Repairer_ marks as solved an incidence, the _Admin_ must be informed.
* When an incidence has been cancelled or deleted, the _Reporter_, _Reviewer_, and _Repairer_ assigned to it must be informed. If at the moment of cancelling it, any of those roles haven't entered into action yet, then nobody with that role is informed. 

# State diagram
![hexagonal_architecture_diagrams drawio](https://github.com/gmartinez1985/hexagonal_architecture/assets/55528370/b8023834-32a3-4506-95e8-827d80d037b1)

