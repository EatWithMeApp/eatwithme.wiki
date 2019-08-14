# Why CI/CD
  
CI/CD means continuous integration and continuous delivery. These two are helpful when releasing apps to app stores. Continuous integration will help the team avoid integration problem by automatic testing. Continuous delivery will at last build one apk file and the app to the app stores.

Once you have all your code and changes going to the same place, you can run some processes on that repository every time something changes:
  1. Run automatic code quality scans on it and generate a report of how well your latest changes adhere to good coding practices
  2. Build the code and run any automated tests that you might have written to make sure your changes didn’t break any functionality
  3. Generate and publish a test coverage report to get an idea of how thorough your automated tests are

# How it works in our group
  
In our plan, there will be two branches: master and development. Development branch is for us to integrate future features, accept pull requests and test the code automatically with unit tests. It will output an .apk. After features of sprints all done and passing the tests, master branch will accept the code as updated version of app. The master branch will be published to play stores/app stores.
  
Now, our group is working on how to build efficient CI/CD for future development. Two of members are trying to test with their own git repos and hopefully will implement the official one.

# CI/CD for Flutter
  
There are several CI/CD supporting flutter: Fledge, Fastlane, and Codemagic. After comparing them, we found that the code magic is convenient and popular one for it provides visual interface and highly automaticity. 
 
Fastlane is the official CI/CD which flutter supports. However, it lacks visual interface and mostly run locally. That will bring inconvenience to out team.
  
Codemagic was developed by a team from Nevercode last year. This is the link: https://codemagic.io. It supports to directly read and test the git repo and control development environment, including version of flutter, or Xcode. Also, it is able to release the app to app stores (required specific accounts), emails, and even slack. This platform has grown to one of the most popular CI/CD for flutter.

# Screenshots

