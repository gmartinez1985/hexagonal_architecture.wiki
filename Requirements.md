# Technical requirements
There will be the follwing types of users: reporter, reviewer and developer.
The API REST must have authentication and roles-... per action.

The system must be able to perform the following actions:
* Create a new incidence. An incidence must have a header and a description (such as an e-mail), and a type (feature or bug). Optionally it can contain an unique attachment in .rar or .zip format (no bigger than 50MB). 
* During the creation process it should also be automatically recorded its creation date and who created it.
* The system can have in parallel up to 10 incidences. The new incoming ones must remain on an iddle state until an old one is finished.
* Special users called reviewers must be able to check the newly created incidences to check if they are well documented or not. In that case they can approve them, cancel them, or ask the creator to add more info and/or correct some fields.

* It must be able to look for existing issues by: current status, creation date (to filter between dates), creator, assigned user, type. The response must be paginated with a default size of 5 results per request.
* It must be able also to look for existing issues by its unique identifier.
* It must be allowed to download the attachment of an incidence.
* It must be possible to delete an incidence.
* The system must allow the edition of the description of an incidint and if attachment (allowing also to remove ir or to append it if it originally doesn't have it), if the reviewer ask the creator to add more infor and/or correct some fields.
* It must be audited all the actions performed over an incidence, adding a version number after each modification by its owner when requested by the refiewer, and when and who did it.