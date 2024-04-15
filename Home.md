## Welcome! 🎈 🪂 

Welcome to the Mesmorize wiki! Here you can find all the details about our project, and how to contribute to it. This is a simple and short project, so we came up with our own organization system to keep things simple and fast!
- See our Domain Model [here](https://github.com/sjavaheri/Mesmorize/wiki/Domain-Model). We started super simple, so this may change a lot!!
- See the features we plan to implement [here](https://github.com/sjavaheri/Mesmorize/wiki/Features)
- The API documentation is now automated and can be accessed [here](http://localhost:8080/swagger-ui/index.html#/) when the application is running

## Tech Stack 👨‍💻 👩‍💻 

- Backend: Java, Spring Boot with method level security at all API endpoints (OAuth2). See notes on Backend Development [here]()!
- Frontend: React (used to be Angular)
- CI with GitHub Actions

## How to Contribute 🧠 💻 

- We keep track of features and tasks we would like to implement on [this](https://github.com/sjavaheri/Mesmorize/wiki/Features) wiki page. Feel free to pull a feature or add one that has not been assigned!
    - Features are specific functionalities of the app, labelled F(number), eg. F1
    - Tasks are more general - code or setup that is required for all features to work. They are labelled T(number), eg. T1
    - For this project, we will unit test repository and service methods, but integration tests will be done with Postman

- Every feature or task has an associated issue. Everyone works on a feature or task within a specific branch 🌲 
    - Issue Names have the format: #FeatureOrTaskNumber - Description of issue. Eg. "T1 - setup the file structure and spring boot method level security, including a login system for accounts"
    - Branch names contain the number of the feature or task you are working on only, eg. F3 if its feature number 3, or T(taskNumber), eg. T1 if it is task number 1
    - Commits within a branch are linked to the issue they address and have the format: "#IssueNumber - Description of progress 😄"

- When a feature or task is complete, a pull request is submitted to dev, the development branch. One person reviews the PR before it is merged to main

- When the first iteration of the functionality is complete, we will merge everything to main!