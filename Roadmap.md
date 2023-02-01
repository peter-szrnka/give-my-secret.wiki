# Introduction
The goal of this page is to collect all tasks that have to be implemented in the future.

# High priority tasks
## Client libraries
### Java 🆗 
Follow the instructions of https://docs.github.com/en/actions/publishing-packages/publishing-java-packages-with-maven 

### Python
Follow the instructions of 
https://realpython.com/pypi-publish-python-package/ 

### NodeJs
Follow the instructions of 
https://medium.com/bb-tutorials-and-thoughts/how-to-write-and-publish-your-own-npm-package-e18d1cafcaf3


## Create comprehensive documentation with examples 
- Create a runnable Java FX client with 
  - a file input that accepts 
  - a keystore
  - url of the gms server
  - Secret ID input
  - Api key input
- Finish the Use case documentations marked with TODO
- Write a page about JKS and PKCS12 keystore, and how can we use them to encrypt the credentials
- LDAP configuration

--- 

# Medium priority tasks

## Keystore enhancements
- Generate keystore function: Implement a function that generates a keystore after the user clicks on a button on the UI.
- Query all aliases from a keystore: Create a function that queries the list of aliases from the input keystore file.
- Keystore downloader: The goal of this new function is to let the users to download their keystore whenever they need it.

## API response caching
As a POC, caching should be implemented.
- https://www.baeldung.com/spring-boot-caffeine-cache
- https://www.geeksforgeeks.org/spring-boot-cache-provider/ 
- https://docs.spring.io/spring-boot/docs/2.1.6.RELEASE/reference/html/boot-features-caching.html 

## Data import/export function

## API usage statistics
Display diagrams regarding to API usage.

## List user events on a new tab for admins
Display user events on the user details page by adding a new tab.

## Message cleanup job
Implement a job that removes the messages older than a specific date.

## Validation messages for forms
All input forms should be enhanced with additional validation.

# Low priority tasks
- Support databases: Oracle
- [FRONTEND] Add “Create new API key, keystore, secret” panel to the home page. This will navigate to the right page. :question_mark:
- [FRONTEND] Add “Number of api keys,keystores,secrets created by users” panel to the home page to display stats for admins. :question_mark:
- [FRONTEND] Reusable frontend component that activates/disables the entity status :question_mark: (block and check icons)
- [FRONTEND] Api should not return the keystore’s confidental data(alias,etc.). Instead, implement a reusable component that queries the right backend service :question_mark:
- [FRONTEND] Create a “Generate API key” button
- [FRONTEND] Create Cookie manager dialog
- [FRONTEND] [BUG] Should not validate user credential for an existing user