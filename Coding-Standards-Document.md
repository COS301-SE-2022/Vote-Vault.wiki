# Coding Standards: Vote Vault

The project uses several libraries to perform the specific functions required. All the code completed is uploaded to the GitHub repository by the team members. 

## Libraries used in the project:
* Website is created using HTML, CSS, Angular and typescript.
* Voting app is created using Ionic Angular, HTML and typescript.
* Blockchain used is Ethereum and solidity as the programming language.
* The database service used is Firestore.
* API is implemented through the Firestore API service. 

## HTML:
* HTML5 must be used where applicable (mainly in frontend). 
* All current HTML standards should be used.

## CSS:
* All CSS must be done in files with the extension .scss.
* Used for styling and responsiveness of front-end components.
* Bootstrap can be used.

## Typescript:
* Must be done in files with the .ts extension.
* All typescript functionalities can be utilised to perform tasks.

## Angular:
* Angular components can be used for front-end services.
* Angular components should be placed in the HTML files.

## Blockchain:
* Blockchain used is Ethereum. 
* All blockchain programming must be done in Solidity with .sol file extension.
* Solidity files must conform to up-to-date Solidity rules and standards. Any Solidity functions can be used.

## Dependencies:
* Blockchain relies on services provided by Ganash and the Truffle suite.
* Database and API relies on services provided by Firestore.
* Some backend services rely on node.js functions.

# File Structure

├── Backend

|&emsp;&emsp;├── Blockchain

|&emsp;&emsp;&emsp;&emsp;├── build //Where smart contracts are handled

|&emsp;&emsp;&emsp;&emsp;├── contracts //Where smart contracts are handled

|&emsp;&emsp;&emsp;&emsp;├── migrations //Where migrations are handled

|&emsp;&emsp;&emsp;&emsp;├── .env

|&emsp;&emsp;&emsp;&emsp;├── bs-config.json

|&emsp;&emsp;&emsp;&emsp;├── package-lock.json

|&emsp;&emsp;&emsp;&emsp;├── package.json

|&emsp;&emsp;&emsp;&emsp;├── send.js

|&emsp;&emsp;&emsp;&emsp;├── truffle-config.js

├── Frontend

|   ├── Voting App

|       ├── VoteVault

|           ├── android //Android build of VoteVault app

|           ├── app

|           ├── e2e

|           ├── ios //IOS build of VoteVault app

|           ├── resources //cordova icon resources

|           ├── src

|               ├── abi //blockchain

|               ├── api //connection to blockchain

|               ├── app //components and source files of app

|               ├── assets //images and icons used for app

|               ├── environments

|               ├── theme //scss global variables

|               ├── global.scss

|               ├── index.html

|               ├── main.ts

|               ├── polyfill.ts

|               ├── test.ts

|               ├── zone-flags.ts

|           ├── Automatically generated ts and json files //testing and dependency files

|   ├── Website

|       ├── Vote-Vault-Website

|           ├── src

|               ├── app

|               ├── assets

|               ├── environments

|               ├── images

|               ├── favicon.ico

|           ├── Automatically generated ts and json files //testing and dependency files