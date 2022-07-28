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

|&emsp;&emsp;├── Voting App

|&emsp;&emsp;&emsp;&emsp;├── VoteVault

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── android //Android build of VoteVault app

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── app

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── e2e

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── ios //IOS build of VoteVault app

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── resources //cordova icon resources

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── src

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── abi //blockchain

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── api //connection to blockchain

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── app //components and source files of app

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── assets //images and icons used for app

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── environments

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── theme //scss global variables

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── global.scss

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── index.html

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── main.ts

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── polyfill.ts

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── test.ts

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── zone-flags.ts

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── Automatically generated ts and json files //testing and dependency files

|&emsp;&emsp;├── Website

|&emsp;&emsp;&emsp;&emsp;├── Vote-Vault-Website

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── src

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── app //source code for website

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── assets //images and icons used for website

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── environments

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── images

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── favicon.ico

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── index.html

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── main.ts

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── polyfills.ts

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── styles.css

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├──test.ts

|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── Automatically generated ts and json files //testing and dependency files