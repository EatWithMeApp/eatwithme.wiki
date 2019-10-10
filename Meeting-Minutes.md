# Quick Links to Specific Meeting Minutes
* [Team Meeting - 31st July 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes/#meeting-31st-july-2019)
* [Team Meeting - 7th August 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes#meeting-7th-august-2019)
* [Team Meeting - 14th August 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes#meeting-14th-august-2019)
* [Client Meeting - 18th August 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes#meeting-18th-august-2019)
* [Team Meeting - 21st August 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes#meeting-21st-august-2019)
* [Client Meeting - 26th August 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes#meeting-26th-august-2019)
* [Team Meeting - 28th August 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes#meeting-28th-august-2019)
* [Team Meeting - 25th September 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes#meeting-25th-september-2019)
* [Client Meeting - 29th September 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes#meeting-29th-september-2019)
* [Team Meeting - 2nd October 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes#meeting-2nd-october-2019)
* [Team Meeting - 9th October 2019](https://github.com/MufasaTheMusician/eatwithme/wiki/Meeting-Minutes#Meeting-9th-October-2019)
***

# Meeting Template
## Logistics
* Time:
* Location:

## Attendance
* Brian, Ben, Joel, Tianning, Tingwei, Guang, Masaba
## Apologies

## Notes

## Actions

***

# Meeting 31st July 2019
## Logistics
* Time: 6pm-7pm
* Location: Marie Ray Teaching Building Room 3.03

## Attendance
* Brian, Ben, Joel, Tianning, Tingwei

## Apologies
* Guang

## Notes
* Current Sprint Wk 2-3
### Future Sprints
* Wk 4 - 5
* Wk 6 - H1 (Audit 2)
* Wk H2 - 7
* Wk 8 - 9
* Wk 10 - 11 (Audit 3)
### Features
* Blocking Users
* Chat Notifications (Push notifications)
* Radial Menu
* Intro Page with Colour
* Animations
* UI Polish 
* Interests
  * Assess UI
  * Assess interests list
  * assess user matching
  * filtering
### Code Base
* Refactor code base to use Provider
* Unit tests
* CI/CD implementation
* App Store/Play Store - Flutter documentation checklist
### Admin/"Marketing"
* Migrate Documentation
* Tagging and formatting of issues/code
* Formatting of wiki
* User Metrics

## Actions
* Refactoring - Brian
* CI/CD - Ben + Tingwei
* Play Store - Ben + Tingwei
* Migrate Docs - Joel + Tianning
* Issues metadata - Joel + Tianning
* Wiki - Joel + Tianning

***
# Meeting 7th August 2019
## Logistics
* Time: 6pm - 7:45pm
* Location: Marie Ray Teaching Building Room 3.03

## Attendance
* Brian, Ben, Joel, Tianning, Tingwei, Guang
## Apologies
* Masaba
## Notes
* Documentation Done - need to update Statement of work for this semester
* Refactoring  - hopefully done by next week
  * Chat needs to be done
  * Testing
  * Profile page
  * No anticipated roadblocks
* Created Codemagic once for Android
  * Dependency Errors
* Try to add comments directly to cards to showcase discussion
* After finishing working on something add quick comment on issue cards
* For next sprint
  * All features from last meeting need to be added as cards to issues (1hr)
  * Link cards to wiki meeting minutes to more easily showcase progress (1hr)
  * Issue Tagging (1hr)
    * Sprints
    * Assignee's
    * Meeting that they are brought up in (e.g. date)
    * Blocked by?
    * Difficulty (story points)
  * CI/CD - migrate CI/CD on local repos to master branch (1-2 weeks)
  * Play Store - set up by Masaba
  * App Store - need Masaba to update personal details and provide Permission Slip
  * Blocking Feature (High Priority) (Dependent on Refactoring)
    * UI button to block from profile page (Block button -> Map Screen)
    * Hide from map
    * Removing Chat
    * Preventing future chat
    * Open Profile from chat
    * Testing
  * Interests
    * Wireframe for new UI
    * UI Testing
    * Building UI
    * Implementing Logic - read/write to Firebase. Picking Interests
    * Firebase - importing interests, scoring system (how matching occurs)
  * Refactoring
    * Login refactor
    * Map + profile card refactor
    * ChatRoom list refactor
    * Chat refactor (unblocks Blocking Users feature)
    * EditProfile refactor

## Actions
* Audit Plan
  * Elevator Pitch + Background of last semester - Guang
    * App MVP 80%
    * built in Flutter after determining bubble.is wasn't suitable
  * Communications (Client Situation, break + current status) - Ben
  * Wiki/documentation changes - Joel
    * Drive -> GitHub
    * Using Wiki + GitHub issues
  * Code Refactoring - Brian
    * Why + brief detail + benefits
  * CI/CD - Tingwei
    * Master/Dev
    * PRs -> Review -> CI/CD
    * dev path to APK, master to App/Play Store
  * Next Sprint - Tianning
    * Tagging
    * CI/CD
    * App/Play Stores
    * Refactoring
    * Interests
    * Blocking

* Issue Tagging - Joel
* CI/CD - Guang + Tingwei
* Refactoring - Brian
* Blocking - Tianning + Joel
* Interests - Brian + Joel + Tianning
  * Building UI
  * Implementing picking interests + Firebase read/write
* Interests - Ben
  * Wireframes
  * UI Testing

***

# Meeting 14th August 2019
## Logistics
* Time: 1800-
* Location: Kambri

## Attendance
* Brian, Ben, Tianning, Tingwei, Guang 
## Apologies
* Joel, Masaba
## Notes
* Status
    * Not much progress since audit
    * Most blocked refactoring is done
* Audit Feedback
     * Mostly positive
     * Improvements from feedback:
         * Implementing a more formal decision making process
         * New feature suggestions given during audit (geographic-constraint security, 'friends of ANU')
         * Breaking down epics more clearly
* Sprint Review + Planning
    * Chat refactoring left to do
    * Unblocked cards should be clear on ZenHub
    * CI CD to be integrated in master/dev branches
        * No exposing API keys
    * Story pointing all the cards for Sprint 2
* Open Day plan
    * Print showcase poster
    * InVision prototype
    * Build on someone's phone
    * UX testing?
* Mentoring Meeting prep
    * Friday 10am
    * Good experience for us and valuable for Masaba
    * Good networking/contact
* Stand up process discussion
    * Check with Masaba would like to receive information
    * Reduce to once a week as we transition to using ZenHub more
* CI/CD discussion
    * Needs to be moved to main branches
* Refactoring discussion
    * Underway. 
    * Hopefully done within the week
## Actions
    * Everyone's ZenHub tasks
    * Book meeting with Masaba
    * Meeting with Craig (CBRIN)
    * Story point estimates
        * Brian: 25 + comms
        * Ben: 12 + comms
        * Guang: 32
        * Tingwei: 32
        * Tianning: 16
        * Joel: 15
***

# Meeting 18th August 2019
## Logistics
* Time:17:00
* Location:Video Call

## Attendance
* Brian, Ben, Tianning, Tingwei, Guang, Masaba
## Apologies
Joel

## Notes
* Update on progress
    * Chat refactor finished
    * CI/CD hopefully finished this sprint
    * Blocking feature focus of this sprint
    * Interests page 
* Update from Masaba
    * Catalyser
        * Education based right now
    * Developer accounts
        * Ben to make Apple dev account
        * Google dev account already created
    * Website
        * GoDaddy account details received
        * Domains purchased
           * Hosting included
* Meeting with Craig
    * Release and get CX feedback as soon as possible
    * Be self-led

## Actions
* New shadows to sign NDA
* Apple Developer accounts
* Mock-up website

***

# Meeting 21st August 2019
## Logistics
* Time: 1800-
* Location: Kambri

## Attendance
* Brian, Ben, Tianning, Tingwei, Guang, Masaba
## Apologies
* Joel

## Notes
* Progress update
  * CI/CD
  * Flare
  * Interests/blocking
  * Refactoring
* Interest database schema (#28)
* Plan next sprint
  * Identify cards that might not be done and need to get split into the next sprint
  * Identify new cards to start on in this sprint
* Estimate next sprint items
  * See board
* Open Day - confirm day, duration, shifts
  * 31st August, will ask for 11-2 shift
* Any points from client meeting
* Make tutorial agenda
  * Interest matching/mapping issue
* Anything we need to prepare for next audit including doco
  * Not just yet

## Actions

***

# Meeting 26th August 2019
## Logistics
* Time: 7:15
* Location: Online

## Attendance
* Brian, Tianning, Tingwei, Guang, Masaba
## Apologies
* Ben, Joel
## Notes

* CI/CD Progress
* Blocking progress (where to split)
  * Reflected in Zenhub
* iOS bug progress
  * Merge coming
* Sprint 2 to 3
  * Reflected in Zenhub
* Confirm alpha release
  * Reflected in Zenhub
* Audit
  * Will record like we did last time for Masaba
* Interests and discussion from tutorial
  * Masaba is on board with ideas so far (see Zenhub)

## Actions

***

# Meeting 28th August 2019
## Logistics
* Time: 6pm
* Location: Kambri

## Attendance
* Brian, Ben, Tianning, Tingwei, Guang, 
## Apologies
Joel, Masaba
## Notes
* CI/CD (including iOS)
* Accounts progress
* Blocking progress
* Interests
  * UI
  * Intro/new account flow
  * Algorithm
    * Explicit/implicit matching + scoring
  * Update cards with designs etc.
* Sprint 3 (building from Brian's initial on Monday)
  * Split outstanding from Sprint 2 into completed and to do for Sprint 3
  * Estimation
  * Allocation
* Audit
  * Intro (Brian)
  * Sprint 2 Events (Tingwei)
    * Bug fixing for iOS devices
    * Interests implementation discussion
    * Flare investigation
    * Begun blocking feature
    * Settings page
  * CI/CD / Accounts (Guang)
    * Dev flow complete
    * Accounts are being configured to implement master flow, Android one is starting to test, iOS needs more client input to make account (owner of company has to approve things directly etc.)
  * Interest implementation (Ben)
    * Option 1: AI vector space (Ben)
    * Option 2: Tree (Brian)
  * Mentoring (Joel)
    * Possible to consult with for any questions, but not a consistent weekly arrangement
  * Sprint 3 + 4 Plan (Tianning)
    * Blocking and notifications features
    * Implementing release to stores
    * Interests feature
* Open Day
  * Allocate shifts
    * 10-12 Ben, Tingwei, Guang
    * 12-14 Brian, Tianning, Joel


## Actions

***

# Meeting 25th September 2019
## Logistics
* Time: 6pm
* Location: Kambri

## Attendance
* Brian, Ben, Tingwei,
## Apologies
Guang, Tianning, Joel, Masaba
## Notes
* States updates:
  * EatWithMe: Pushed to Google Play as Beta testing. Feedback channel works fine. 
  * Tingwei: Chatting Notification in process
  * Ben: UI, including Buttons and pins in process
  * Brian: Solve the bug of login of EatWithMe Beta version (Need more tests)

* Plan:
  * Matching Interests
  * Reimplement UI
  * Update card regularly

***

# Meeting 29th September 2019
## Logistics
* Time: 4pm
* Location: Video Call

## Attendance
* Brian, Ben, Masaba
## Apologies
Guang, Tianning, Joel, Tingwei
## Notes
* States updates:
  * EatWithMe: Pushed to Google Play as Beta testing. Feedback channel works fine. 
  * Tingwei: Chatting Notification in process
  * Ben: UI, including Buttons and pins in process
  * Brian: Patched bugs from initial release. Helping with notifications. User filtering. General assistance.

* Release goals:
  * Stable Beta for handover
    * Without a development team to perform production support it wouldn't be feasible to conduct a full release.
    * Scope:
      * Updated UI
      * Chat notifications
      * Interest filtering
      * Safety warning splash screen will take the place of safe-zones/times
        * More scalable and requires less manual maintenance 
  * Masaba is comfortable with the changes to scope

* Handover:
  * Handover will transfer Github, Codemagic and Firebase accounts to Masaba
  * We'll create a document with all websites, their purposes and associated account details
  * Masaba is unsure where she'll take the app once we step off.

* To do:
  * Website hosting / business email
    * Masaba to get GoDaddy Web Hosting
    * Ben to create website landing page
  * Apple Dev account
  * Share beta with shadow team
    * To collect feedback for Masaba's use. Won't be able to integrate changes by the deadline.

***

# Meeting 2nd October 2019
## Logistics
* Time: 6 - 8pm
* Location: Kambri

## Attendance
* Brian, Ben, Guang, Tingwei
## Apologies
Tianning, Joel
## Notes
* Masaba will need GoDaddy Hosting paid for by Friday the 4th of the October
  * Otherwise we won't be able to do an IOS release.
* Release goals:
  * Polish UI
  * Open Beta
    * Whatever stable build we have by the deadline
  * Blocking
  * Chat notifications
* Handover:
  * Brian to transfer Repo and Firebase to EatWithMe account
  * Documentation to be made by other members
    * CI/CD Documentation being worked on by Guang 

***

# Meeting 9th October 2019
## Logistics
* Time: 6pm - 8 pm
* Location: Kambri

## Attendance
* Brian, Ben, Joel, Tianning, Tingwei, Guang
## Apologies  
* Masaba
## Notes
### Feature List Comparison
* Semester 1
  * Pre-deployment
  * Users
  * Chat Room
  * Map
  * Basic Profile Customisation
* Semester 2
  * Bug fix for login (loading screen)
  * Filter people based on interests
  * Improved menu UI
  * Released to Play Store
  * Improved 'profile customisation'
  * Select interets from list
  * Refactored code to run more efficiently and reduce database reads/write
### Demo
* Login
* Show map
* Pick a pin
* Chat with person
* Edit profile
* Change interests
* Filter people

### Comms and Teamwork
* Slack
* Github
* Codemagic
* Firebase
* Decisions were made in meetings or over Slack if they were minor
* Audit reflections discussed in next meeting (in minutes)

### Key Decisions
* Change in scope due to change in time commitments from team
* Changed geography safety feature to naming notification like Uber do
* Lack of client communication resulted in the team picking what features we thought were the most important, then conferred with client when she was next available
* iOS account could not be made in time (4/10) so we focused efforts on Android release
* Decision to open beta (region locked to Australia) and lift the email restrictions so client can use it in the future outside of ANU

### Handover and Release
* Github, Codemagic, Firebase, and Google APIs all in info.eatwithmeapp@gmail.com
* LastPass account created for Github password (Google password does all Google services)
* Open beta on Play Store, region lockde to Australia

### Reflection
* Better use of story points for estimating workload
* Spent a lot of time interest matching before break, should have been shelved earlier
* Team communication started to want towards the end, making it difficult to accurately determine workload and when things would be completed by

## Actions

## Audit Preparation
* Feature List Comparison - Guang
* Demo - Tingwei
* Comms and Teamwork - Tianning
* Key Decisions - Ben
* Handover and Release - Joel
* Reflection - Brian
***
