# Architectural design strategy 
Architectural design strategy choice for this system is decomposition since the flow and logistics of the system is crucial for the system to satisfy the functional requirements. 

# Architectural styles
Our system uses the three-tier architecture in combination with the model-view-controller architectural design pattern. 

Model-view-controller pattern:
- Model: the application’s data structure. It coordinates the logic of the application in the context of user input, application events and calculations.
- View: the pages that the user will see and interact with.
- Controller: reads input from the user to be sent as parameters in relevant functions

Three-tier pattern:
- The presentation tier consists of the model-view-controller design pattern, where the user interface is represented. 
- The application tier processes commands and transports data between the data tier and presentation tier. It consists of service files and API’s that provides the presentation tier with data fetched from the data tier.
- The data tier consists of the blockchain and database (firebase) where data is stored and retrieved from. The data is fetched by the application tier API’s and services and transported to the presentation tier where it is displayed in the view component of the model-view-controller pattern.

# Architectural quality requirements
Performance Quality Requirements:
- The system must be able to handle many votes being cast at the same time without a noticeable loss to performance. (Scalable up to 1000 votes in 3 seconds)
- When casting a vote the system must record and store the vote instantaneously.

Reliability Quality Requirements
- The blockchain must be up and running at all times.
- The database must be up and running at all times.
- The system must not crash during any point of the voting process.

Scalability Quality Requirements
- The system must be able to accommodate different types of elections.
- The system must be able to handle elections which have a small voter turnout, to elections with a large voter turnout.

Security Maintainability Quality Requirements
- The storage/counting of votes must not be compromised at any point in time since the results must be viewable in the future.
- Only admins must be able to create elections and start and end elections. (role control)

Usability Quality Requirements
- The app must be easy to use for voting officials.
- The process of registering a voter or generating ballots must be streamlined so that it can be done in a quick and efficient manner.
- The website must have a clear indication of where to view what results/statistics.

# Architectural design & pattern
![architecute](https://user-images.githubusercontent.com/93199902/172950814-81a1720b-07f9-41f3-ba90-0301b3c58b59.png) 

# Architectural constraints
- Votes have to be stored on a blockchain instead of a database.

# Deployment Diagram
![Deployment Diagram](https://user-images.githubusercontent.com/93200003/193080226-2b4884f1-3c97-4151-83ee-c42ba7e82e56.jpg)


# Technology choices
## Ionic Angular for voting app, Angular for website:

Ionic Angular was an obvious choice for multiple mobile platforms since a single codebase can be used to build for iOS and Android.
The reason we chose Angular as the framework and not Vue or React was because of security. Voting is security-sensitive, and since Angular is the most secure client-side web framework, it was an obvious choice.

Pros of Angular:
- Two-way data binding: easier data capturing and editing, enhancing UI/UX.
- Dynamic content generation.
- Dependency injection.

Cons of Angular:
- Performance: dynamic applications can have inhibited performance due to size.

## Firestore for database (data-tier):

Firestore is a scalable, real time NoSQL database with strong reliability.
The reason Firestore is used for the system is because of it’s availability and 
scalability, which is necessary to satisfy the system’s quality requirements.
		
Pros of Firestore:
- High scalability and reliability.
- Authentication.
- Real-time data storage and retrieval.

Cons of Firestore:
- Slower than some other technologies.
- Some testing drawbacks.
