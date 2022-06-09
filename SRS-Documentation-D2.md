# Introduction
  
  The purpose of the project is to develop a secure mobile application for voting/election purposes and a website for unrestricted access to voting results. Vote Vault aims to automate the voting process in a decentralized and transparent manner, to save and verify a vote and to make the results available for the public to view on a website. 

The voting system utilizes a mobile application on which voting officials will need to register voters as well as generate ballots for any election that is to be held. The results of the election, and all previous elections, will be displayed on the above mentioned website together with some statistics such as age demographic.

# User characteristics

  ## Voters
   - Voters will use the application to cast a vote in an election.
   - Voters will use the website to view the results of an election.
  ## Voting Officials
   - Voting Officials will use the application to:
        * Register voters so that they will be able to vote in the upcoming election.
        * Add nominees to voting ballots using a dashboard.

# Functional requirements

  ## Use Cases
1. Ballot Forms Use Case Diagram

![image](https://user-images.githubusercontent.com/93199902/168149547-7dfb4bc8-31e9-40fc-863c-a1f18f2b330a.png)

2. Website Displaying Results Use Case Diagram

![image](https://user-images.githubusercontent.com/93199902/168149471-f8555b9d-ae96-4428-a640-f1baf3dafe4a.png)

3. Voter Registration Use Case Diagram

![image](https://user-images.githubusercontent.com/93199902/168149873-909c3a42-126d-4903-b8c5-bab36e0e0b34.png)

  ## Requirements
   1. A voting official must be able to log into the mobile application in which they gain authority to assist in registering voters.
   2. A voter must be able to scan their ID on the mobile app to complete the voting process.
   3. A vote, together with other information from the voting process, must be stored on the blockchain.
   4. The blockchain application must make use of smart contracts to count and register votes.
   5. The website must allow the public to see the voting progress and the website will also show validated votes from the blockchain as well as other voting metrics like voter turnout, voter age distribution etc.
   6. Voting forms must be created dynamically according to the voting occasion. Added voting fields must not be hardcoded.
   7. The mobile application must render the voting forms according to predefined standard.
   8. Voters must have the option to register through the mobile application by scanning their ID and receiving the same voting form as with voting at a voting stand with a voting official present.

  ## Subsystems
   1. Get First Name
   2. Get Last Name
   3. Get ID Number
   4. Scan ID
   5. Home Page
   6. Analytics Page
   7. Vote Results Page
   8. How To Page
   9. Generate Voting Ballots
   10. Cast Vote

# Service Contracts
# Class diagram
![VoteVaultClassDiagram](https://user-images.githubusercontent.com/86471999/168172003-514101ba-fb2b-4108-89de-ae2b7da0c4c7.jpg)
# Quality requirements

  ## Performance Quality Requirements
   1. The system must be able to handle a large amount of votes being cast at the same time without a noticeable loss to performance.
   2. When casting a vote the system must record and store the vote instantaneously.

  ## Reliability Quality Requirements
   1. The system must not crash during any point of the voting process.

  ## Scalability Quality Requirements
   1. The system must be able to accommodate different types of elections.
   2. The system must be able to handle elections which have a small voter turnout, to elections with a large voter turnout.

  ## Security Maintainability Quality Requirements
   1. The storage/counting of votes must not be compromised at any point in time since the results must be viewable in the future.
   2. No one must have access to the results of elections.

  ## Usability Quality Requirements
   1. The app must be easy to use for voting officials.
   2. The process of registering a voter or generating ballots must be streamlined so that it can be done in a quick and efficient manner.
   3. The website must have a clear indication of where to view what results/statistics.
# Trace-ability matrix
![image](https://user-images.githubusercontent.com/93199902/168167518-2bb61c85-7fc3-4545-80f0-776bc59ff981.png)
