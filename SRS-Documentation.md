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
   - A voting official must be able to log into the mobile application in which they gain authority to assist in registering voters.
   - A voter must be able to scan their ID on the mobile app to complete the voting process.
   - A vote, together with other information from the voting process, must be stored on the blockchain.
   - The blockchain application must make use of smart contracts to count and register votes.
   - The website must allow the public to see the voting progress and the website will also show validated votes from the blockchain as well as other voting metrics like voter turnout, voter age distribution etc.
   - Voting forms must be created dynamically according to the voting occasion. Added voting fields must not be hardcoded.
   - The mobile application must render the voting forms according to predefined standard.
   - Voters must have the option to register through the mobile application by scanning their ID and receiving the same voting form as with voting at a voting stand with a voting official present.

  ## Subsystems
   The subsystems are indicated with the "<<includes>>" and "<<extends>>" tags in the use case diagrams at the start of this section.

# Service Contracts
# Class diagram
# Quality requirements
# Trace-ability matrix