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
   - A voting official will be able to login to the mobile application in which they gain authority to assist in any registration problems regarding voters.
   - A voter should be able to scan their ID on the mobile app to complete the voting process.
   - A vote together with other information from the voting process should be stored on the blockchain.
   - A blockchain application should make use of smart contracts to count and register votes.
   - The website should allow the public to see the voting progress and the website will also show validated votes from the blockchain as well as other voting metrics like voter turnout, voter age distribution etc.
   - Different voting occasions should call for dynamically created voting forms with added voting fields that are not hard coded for each voting occasion with regards to the specific voting event.
   - Front-end (Mobile application) should render the the form according to predefined standard.
   - Voters should have a alternative to registering with a voting official. They should be able to register through the mobile application by scanning their ID and receiving the same voting form as with voting at a voting stand with a voting official present.

  ## Subsystems

# Service Contracts
# Class diagram
# Quality requirements
# Trace-ability matrix