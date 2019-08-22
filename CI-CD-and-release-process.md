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

# Release process 
## 1.Android (google play)
Overall [instruction](https://support.google.com/googleplay/android-developer/answer/113469#store_listing)  

1. Turn our app to APK format. Android App Bundle is recommended by google play.(The Android App Bundle is Android's new, official publishing format that offers a more efficient way to build and release your app. )
2. upload(include register as a developer, set region and language and so on (easy))
Release test vision:  https://support.google.com/googleplay/android-developer/answer/3131213
3. Prepare for a Google Play store listing :https://developer.android.com/distribute/best-practices/launch/store-listing.html
4. Because your testers can't leave public reviews on Google Play, it's a good idea to include a feedback channel or let your users know how they can provide you with feedback (by email, website, or a message forum).


Ps: there is a limit for the version and size of APK


## 2.Apple (Apple Store)
1. Upload beta build in App Store Connect.
2. internal test(up to 25 testers),external test(up to 10,000 testers).When you add the first build of your app to a group, the build gets sent to beta app review to make sure it follows the [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/). 
3. Using testers’ email address or public links to invite tester.
4. Testers need to download TestFlight to make installation sample.(IOS 8 or later required)

	Ps :In App store Review Guideline, there is a part about data security and legal. 


