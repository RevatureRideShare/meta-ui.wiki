This is a meta repository for the Revature Rideshare UI services

For more information on the UI services architecture:
* [**Architecture**](https://github.com/RevatureRideShare/meta-ui/wiki/Architecture)

# Angular
A framework for developing powerful and responsive Single-Paged Applications. 
## Resources: 
* [**Angular Documentation**](https://angular.io/docs)
* [**Http Interceptor article**](https://blog.angulartraining.com/http-interceptors-in-angular-61dcf80b6bdd)

## How to run RideShare Angular project
* After cloning the ui-core repository, open the RideShare folder with Visual Studio Code and run ```npm run install```. This will install all of the dependencies tied to the application.
* Once all of the dependencies have been installed, "ng serve" will run the server on a specified port (default: 4200).

# NgRx
NgRx is an Angular dependency that heavily works off of RxJs. It is useful for developing a persistent state throughout the Angular application where values will contain a single point of truth.

## Redux
Redux is a developer tool used to debug the NgRx state. It watches for dispatched actions and tracks the changes between each action. For Chrome, it requires an extension to be installed (located in Resources).

## Resources:
* [**NgRx Documentation**](https://ngrx.io)
* [**Medium article on NgRx**](https://medium.com/frontend-fun/angular-ngrx-a-clean-and-clear-introduction-4ed61c89c1fc)
* [**Redux Extension for Chrome**](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=en)
* [**Redux Information**](https://www.youtube.com/watch?v=f97ICOaekNU)

# JSON Server
JSON Server is a Javascript dependency used for creating a local, front-end database using JSON files as the storage system. It is fully RESTful, meaning you can send requests at it and expect information to be created, read, updated and deleted in a RESTful manner. It is incredibly useful for testing requests and data transfer without the need for backend.

## How to run JSON Server in RideShare Angular project
* Make sure to have run npm install at least once.
* In package.json, there are scripts with the json-server prefix. These contain the specific json-server commands with additional configuration options on how to run the json-server. To modify these configurations, look for the .configuration.json file (example: user-table.configuration.json) located within the src/app/json-server folder.
* Once the configuration has been set, run the script with npm run. Example: "npm run json-server-user"

## Resources:
* [**JSON Server Documentation**](https://github.com/typicode/json-server)