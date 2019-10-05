# Overview 

We chose to use CI/CD for our app development, CI/CD means continues integration and continuous delivery, these two will be helpful when we want to release app to the app stores. Continuous integration will help us avoid integration problem by automatic testing and continuous delivery will build the latest version of the app and the related apk files to the app store.

# Tool we use 

We have chosen to use **Codemagic** as our tool for developing CI/CD for our app. There are three branches: master, development and QA, master branch will accept the code as updated version of app and will be published to play stores/app stores, the development branch is built for us to integrate future features and accept pull requests and test all the code automatically with unit tests we created, and the “QA” stands for “Quality Assurance” that is the process of reaching or upholding a desired level of quality in our app, it is crucial to focus on every stage of the process, from growing ideas to long-term maintenance.

# Technical problems

## More branches

If you want to include more branches in Codemagic, first step is go to "Workflow settings" and click "Duplicate workflow", then you need to change the name of the new workflow you created, then go to the "Build triggers" and set a trigger on this new branch, remember to have "Trigger on every push" ticked, when all done click "save" to save the changes you made.

## Hide credential information

Codemagic provides "environment variables" that are useful for storing information that you do not want to store in the repository, such as your credentials or workflow-specific data, you make use of a number of read-only environment variables that Codemagic exports to customize your builds. The link below describes in detail how to add credential information as environment-variables in Codemagic.

[How to add environment-variables](https://docs.codemagic.io/building/environment-variables/)
