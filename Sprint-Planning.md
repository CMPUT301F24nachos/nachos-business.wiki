# Overview
Sprint Planning and Reviews: Maintain a record of what user stories are planned for each weekly sprint at its start, including who is to work on them.

## Iteration 1 (Oct 19-25):
****Aaron****

Goal: Create Dashboard view. Add facility creation, facility db controller. 

- Generate and Edit facility profiles (Aaron)[#66](https://github.com/CMPUT301F24nachos/nachos-business/issues/66)

****Ruchali:****

Goal: Complete Browsing Ability for Admins (No Images Yet)

Completed: Started Work on Admin Navigability including the Browse Profile and Browse Events Features, this included navigating between the screens with dialog boxes. 

Goal not met. 

****Umer****

Goal: Worked on registration setup and profile creation with Tim. Especially worked on upload image. Set up identification by device.

Goals not met; the functionality worked but the profile images were not yet being uploaded to a cloud-hosted file storage. Managed to successfully set up identification of user devices.

****Ryan****

Goal: Work on Create Event.

Goals partially met.

Related Issues: [#50](https://github.com/CMPUT301F24nachos/nachos-business/issues/50) [#17](https://github.com/CMPUT301F24nachos/nachos-business/issues/17) [#20](https://github.com/CMPUT301F24nachos/nachos-business/issues/20) [#26](https://github.com/CMPUT301F24nachos/nachos-business/issues/26) [#83](https://github.com/CMPUT301F24nachos/nachos-business/issues/83)

****Tim****

Goal: Created User class and setup firebase db. Connect user registration front end and back end. Setup device identification

Related issues: [#65](https://github.com/CMPUT301F24nachos/nachos-business/issues/65) [#3](https://github.com/CMPUT301F24nachos/nachos-business/issues/3) [#69](https://github.com/CMPUT301F24nachos/nachos-business/issues/69)

****Raphael****

Goal: Worked on update profile front end in order for backend to be implemented properly. 

Goal met.
Related issues: [#4](https://github.com/CMPUT301F24nachos/nachos-business/issues/4)

## Iteration 2 (Oct 26-Nov 1):
****Aaron****

Goal: Write unit tests for Facility related items. Add views for organizer.

Issues: Trying to create testing with DB related items led to a lot of time trying to understand mocking a firestore db. Spent a lot of time working on this.
- Create and Manage Facility Profile (Aaron)
[#117](https://github.com/CMPUT301F24nachos/nachos-business/issues/117)

**Ruchali:**

Goal: Complete Browsing Ability for Admins (With Profile Images)

Completed: Finished up Admins ability to browse all events and all profiles, as well as profile images. 

Goal met. 

Related Items [#44](https://github.com/CMPUT301F24nachos/nachos-business/issues/44) , [#43](https://github.com/CMPUT301F24nachos/nachos-business/issues/43), [#40](https://github.com/CMPUT301F24nachos/nachos-business/issues/40), [#60](https://github.com/CMPUT301F24nachos/nachos-business/issues/60)

****Umer****

Goal: Setup image upload to firebase storage, show profile, update profile, remove images, deterministic profile images, get geolocation of user.

Goals not met; image upload successfully done, profile successfully shown, geolocation code worked but had to be implemented elsewhere (overall completed in terms of standalone functionality), update profile not fully finished, remove images not fully implemented, and deterministic profile images not yet setup

Related Issues:
[#73](https://github.com/CMPUT301F24nachos/nachos-business/issues/73) [#30](https://github.com/CMPUT301F24nachos/nachos-business/issues/30) [#7](https://github.com/CMPUT301F24nachos/nachos-business/issues/7) [#6](https://github.com/CMPUT301F24nachos/nachos-business/issues/6) [#72](https://github.com/CMPUT301F24nachos/nachos-business/issues/72) [#5](https://github.com/orgs/CMPUT301F24nachos/projects/4/views/1?filterQuery=milestone%3A%22Halfway+Point%22&pane=issue&itemId=82330575&issue=CMPUT301F24nachos%7Cnachos-business%7C5) [#71](https://github.com/CMPUT301F24nachos/nachos-business/issues/71) [#4](https://github.com/CMPUT301F24nachos/nachos-business/issues/4) [#69](https://github.com/CMPUT301F24nachos/nachos-business/issues/69) [#70](https://github.com/CMPUT301F24nachos/nachos-business/issues/70)

****Ryan****

Goal: Finish Create Event, began working on edit events.

Goals met.

Related Issues: [#64](https://github.com/CMPUT301F24nachos/nachos-business/issues/64) [#26](https://github.com/CMPUT301F24nachos/nachos-business/issues/26) [#20](https://github.com/CMPUT301F24nachos/nachos-business/issues/20) [#83](https://github.com/CMPUT301F24nachos/nachos-business/issues/83)

****Tim****

Goal: Create event class and db manager class, implement waitlist backend

Issues: Took some time to figure out how to setup events and what way we wanted to store them in the db


Related issues: [#17](https://github.com/CMPUT301F24nachos/nachos-business/issues/17) [#53](https://github.com/CMPUT301F24nachos/nachos-business/issues/53) 

****Raphael**** Work on the notification features and try to implement a working notification fragment and worked on trying to implement a pop-up notification. Also worked on trying to implement a working send notification fragment.

Goal half met. Was able to make a working notification fragment but could not connect it to the other code and could not finish making a pop-up notification.

Related issues:
[#75](https://github.com/CMPUT301F24nachos/nachos-business/issues/75)
[#121](https://github.com/CMPUT301F24nachos/nachos-business/issues/121)
[#74](https://github.com/CMPUT301F24nachos/nachos-business/issues/74)
[#48](https://github.com/CMPUT301F24nachos/nachos-business/issues/48)
[#34](https://github.com/CMPUT301F24nachos/nachos-business/issues/34)
[#25](https://github.com/CMPUT301F24nachos/nachos-business/issues/25)
[#8](https://github.com/CMPUT301F24nachos/nachos-business/issues/8)

## Iteration 3 (Nov 2-Nov 8)

****Aaron****

Goal: Generate QR codes. Create Event Registration fragments. Implement camera scanning to navigate to Event Registration. Get Event Registration working for user's to sign up / leave events. 

Issues: Getting geolocation took some time as it was an asynchronous call and took some time to debug this issue.

- US 02.01.01 O - QR - Generate QR for Newly Created Events (Aaron)
[#18](https://github.com/CMPUT301F24nachos/nachos-business/issues/18)
- US 01.06.01 E - QR - Scan QR and View Event Details (Aaron)
[#13](https://github.com/CMPUT301F24nachos/nachos-business/issues/13)
- Entrant - View event details and sign up for events through QR codes (Aaron)
[#63](https://github.com/CMPUT301F24nachos/nachos-business/issues/63)
- US 01.06.02 E - QR - Scan QR and Sign Up for Event (Aaron)
[#14](https://github.com/CMPUT301F24nachos/nachos-business/issues/14)
- Organizer - Hash data storage of QR codes (Aaron)
[#81](https://github.com/CMPUT301F24nachos/nachos-business/issues/81)
- Entrant - Implement Waiting List Functionality for Event Lottery (Aaron)
[#67](https://github.com/CMPUT301F24nachos/nachos-business/issues/67) (Aaron)
- US 01.01.02 E - WL - Leave/Unjoin Waiting List
[#2](https://github.com/CMPUT301F24nachos/nachos-business/issues/2)
- US 01.01.01 E - WL - Join Waiting List (Aaron)
[#1](https://github.com/CMPUT301F24nachos/nachos-business/issues/1)
- Entrants - Implement Leave/Unjoin Waiting List Functionality for Event Lottery (Aaron)
[#68](https://github.com/CMPUT301F24nachos/nachos-business/issues/68)
- US 02.01.01 O - QR DB - Store QR Hashdata in Database. (Aaron)
[#23](https://github.com/CMPUT301F24nachos/nachos-business/issues/23)
- Entrant - Geolocation warning (Aaron)
[#80](https://github.com/CMPUT301F24nachos/nachos-business/issues/80)
- US 01.08.01 E - Geolocation Warning (Aaron)
[#116](https://github.com/CMPUT301F24nachos/nachos-business/issues/116)

**Ruchali:**

Goal: Give Admin the ability to remove profile images, profiles, events, facilities, QR Codes

Completed: Finished up all profile removal tasks this included opening the profile in a new view. Able to open event in a new view. Finished up all halfway point event admin features, remove event, facility, qr. 

Goal  met. 

Related Items [#36](https://github.com/CMPUT301F24nachos/nachos-business/issues/36) , [#45](https://github.com/CMPUT301F24nachos/nachos-business/issues/45), [#55](https://github.com/CMPUT301F24nachos/nachos-business/issues/55), [#58](https://github.com/CMPUT301F24nachos/nachos-business/issues/58), [#61](https://github.com/CMPUT301F24nachos/nachos-business/issues/61),[#62](https://github.com/CMPUT301F24nachos/nachos-business/issues/62),[#39](https://github.com/CMPUT301F24nachos/nachos-business/issues/39),[#37](https://github.com/CMPUT301F24nachos/nachos-business/issues/37). 

****Umer****

Goal: Finish profile image removal, setup deterministic profile image creation, finish update profile, setup event image upload and edit.

Goals met except for event image upload and edit.

Related Issues [#73](https://github.com/CMPUT301F24nachos/nachos-business/issues/73) [#7](https://github.com/CMPUT301F24nachos/nachos-business/issues/7) [#70](https://github.com/CMPUT301F24nachos/nachos-business/issues/70) [#69](https://github.com/CMPUT301F24nachos/nachos-business/issues/69) [#4](https://github.com/CMPUT301F24nachos/nachos-business/issues/4) [#21](https://github.com/CMPUT301F24nachos/nachos-business/issues/21) [#24](https://github.com/CMPUT301F24nachos/nachos-business/issues/24) [#22](https://github.com/CMPUT301F24nachos/nachos-business/issues/22)

****Ryan****

Goal: Worked on Uploading/editing events and viewing events made by a organizer. Also did UML, and fixed many merge conflicts and bugs during finalization.

Goals met, bugs squashed, merges unconflicted, branches repaired.

Related [#85](https://github.com/CMPUT301F24nachos/nachos-business/issues/85)

****Tim****

Goal: Finish event and waitlist backend classes. Create waitlist view frontend. Write unit tests for waitlist and events


Issues: This took some time as it depended on many other parts of the code, so fitting them all together was time consuming.



Related issues: [#67](https://github.com/CMPUT301F24nachos/nachos-business/issues/67) [#2](https://github.com/CMPUT301F24nachos/nachos-business/issues/2) [#68](https://github.com/CMPUT301F24nachos/nachos-business/issues/68) [#26](https://github.com/CMPUT301F24nachos/nachos-business/issues/26) [#84](https://github.com/CMPUT301F24nachos/nachos-business/issues/84) [#20](https://github.com/CMPUT301F24nachos/nachos-business/issues/20) [#31](https://github.com/CMPUT301F24nachos/nachos-business/issues/31) [#52](https://github.com/CMPUT301F24nachos/nachos-business/issues/52) [#53](https://github.com/CMPUT301F24nachos/nachos-business/issues/53)

****Raphael****

Goal: Complete the UML diagram and apply JUnit and UI testing to the Admin browsing folder.

Completed the UML diagram and was able to add JUnit testing to admin browse but could not get UI to work.

## Iteration 4 (Nov 9 - 21) (Reading Week Included)

****Aaron****

Goal: Clean up some duplicated classes. Update geolocation call when joining an event. Created the Dashboard List of Events the device's user are in. Added functionality to move from wait list -> invite list, invite list -> accepted list, invite list -> canceled list. Added UI for views on moving between lists. Fix bugs with event constructors. 

Completed: All goal activities.

**Ruchali**

Goal: Review admin features that were added last minute to make sure they function as required and are user friendly. Add functionality for Admin to browse event images - [#38](https://github.com/CMPUT301F24nachos/nachos-business/issues/38), [#56](https://github.com/CMPUT301F24nachos/nachos-business/issues/56)

Outcome: Found some button visibility issues through admin deletes that need to be updated, issue with QR image showing up and a concern with facility removal, able to implement the visibility fixes (locally). Was unable to complete event image features as the feature was blocked by issues with uploading the images in the first place. 

****Umer****
Goal: Improve code for the profile updating, profile creation, profile image upload/deletion/updating, and planning next steps for the rest of the project.

Completed: All goals.

****Raphael****

Goal: Work on implementing the push notifications across all the user stories and run tests to ensure they run properly. I focused on getting FirebaseMessaging to work alongside a test event to get invited to it.
Was able to figure out some push notifications with the test button and the firebase test features to send on my phone while the app is closed. But I could not figure out how to implement it properly with the legacy changes in firebase.

Related issues: [#121](https://github.com/CMPUT301F24nachos/nachos-business/issues/121), [#74](https://github.com/CMPUT301F24nachos/nachos-business/issues/74), [#34](https://github.com/CMPUT301F24nachos/nachos-business/issues/34), [#29](https://github.com/CMPUT301F24nachos/nachos-business/issues/29), [#11](https://github.com/CMPUT301F24nachos/nachos-business/issues/11), [#75](https://github.com/CMPUT301F24nachos/nachos-business/issues/75), [#35](https://github.com/CMPUT301F24nachos/nachos-business/issues/35), [#8](https://github.com/CMPUT301F24nachos/nachos-business/issues/8), [#9](https://github.com/CMPUT301F24nachos/nachos-business/issues/9), [#25](https://github.com/CMPUT301F24nachos/nachos-business/issues/25), [#78](https://github.com/CMPUT301F24nachos/nachos-business/issues/78), [#79](https://github.com/CMPUT301F24nachos/nachos-business/issues/79), [#12](https://github.com/CMPUT301F24nachos/nachos-business/issues/12)

****Tim****

Goal: Fix issues with the waitlist queries and retrieval from db. Add sorting functionality. Improve UI for lists

Completed: All goals

Related issues: [#82](https://github.com/CMPUT301F24nachos/nachos-business/issues/82), [#52](https://github.com/CMPUT301F24nachos/nachos-business/issues/52), [#31](https://github.com/CMPUT301F24nachos/nachos-business/issues/31), [#53](https://github.com/CMPUT301F24nachos/nachos-business/issues/53), [#19](https://github.com/CMPUT301F24nachos/nachos-business/issues/19), [#32](https://github.com/CMPUT301F24nachos/nachos-business/issues/32)

****Ryan****

Goal: Fix constraint issues within the XML, and created more value checks for user input when editing or creating an event.

Completed: Constraints and partially completed value check

Related issues [64](https://github.com/CMPUT301F24nachos/nachos-business/issues/64), [85](https://github.com/CMPUT301F24nachos/nachos-business/issues/85), [83](https://github.com/CMPUT301F24nachos/nachos-business/issues/83)

## Iteration 5 (Nov 22 - 28) 

****Aaron****

Goal: address the halfway comments: added documentation to missing classes, updated UI background for screen to match systems standard. Give users second chance to be drawn. Add functionality to randomly draw a new user from the wait list and move to the invite list if a user cancels the invite. Bug fixes for event creation on facility update. Found that we had the event creation directly in the facility callback so whenever a facility was updated, it would trigger duplicate event creation. Took way to long to figure that out. 

**Ruchali**

Goal: Add in local admin visibility features to main, and implement cascade deletes for when a facility is deleted. Add in Admin image browsing if no longer blocked. 

Outcome: Found some button visibility issues through admin deletes that need to be updated, issue with QR image showing up and a concern with facility removal- although cascade implemented, able to implement the visibility fixes. [#158](https://github.com/CMPUT301F24nachos/nachos-business/pull/158). Added cascade deletes, found bug related to facilities which put PR on hold for a good portion of the iteration. Started with admin event image views.

Iteration 5 Backlog items complete - Iteration Goal Met. 

****Umer****
Goals: Working on event poster uploading, improving some event creation functionality and backend logic, and creating event poster updating. Also tested other functionality in conjunction extensively and had to improve some of the event ID setup. Worked on database functions related to all images and improved them greatly. Issues: [#22](https://github.com/CMPUT301F24nachos/nachos-business/issues/22) [#85] (https://github.com/CMPUT301F24nachos/nachos-business/issues/85) [#24](https://github.com/CMPUT301F24nachos/nachos-business/issues/24) [#21](https://github.com/CMPUT301F24nachos/nachos-business/issues/21)
Completed: All goals.

****Raphael****

Goal: Continue to work on the push notifications, and focus on figuring out how to connect the FCM token to the events such that I could use the tokens made by each android phone and pass it to the FirebaseMessagingService to do a push notification.
I could not figure out the logic behind it and also found out that I did not have to work on push notifications as OS notifications were acceptable for notifications. I shifted my focus to applying OS notifications and began creating skeleton code across the waitlist to help prepare for the notification implementation.

Related issues: [#121](https://github.com/CMPUT301F24nachos/nachos-business/issues/121), [#74](https://github.com/CMPUT301F24nachos/nachos-business/issues/74), [#34](https://github.com/CMPUT301F24nachos/nachos-business/issues/34), [#29](https://github.com/CMPUT301F24nachos/nachos-business/issues/29), [#11](https://github.com/CMPUT301F24nachos/nachos-business/issues/11), [#75](https://github.com/CMPUT301F24nachos/nachos-business/issues/75), [#35](https://github.com/CMPUT301F24nachos/nachos-business/issues/35), [#8](https://github.com/CMPUT301F24nachos/nachos-business/issues/8), [#9](https://github.com/CMPUT301F24nachos/nachos-business/issues/9), [#25](https://github.com/CMPUT301F24nachos/nachos-business/issues/25), [#78](https://github.com/CMPUT301F24nachos/nachos-business/issues/78), [#79](https://github.com/CMPUT301F24nachos/nachos-business/issues/79), [#12](https://github.com/CMPUT301F24nachos/nachos-business/issues/12)

****Tim****

Goal: Improve functionality for sampling entrants, update javadocs, write up some unit tests and update the ui mockups

Completed: All goals

Related Issues: [#51](https://github.com/CMPUT301F24nachos/nachos-business/issues/51), [#27](https://github.com/CMPUT301F24nachos/nachos-business/issues/27), [#54](https://github.com/CMPUT301F24nachos/nachos-business/issues/54), 
[#33](https://github.com/CMPUT301F24nachos/nachos-business/issues/33)

****Ryan****

Goal: Completed value checks and moved onto trying to get push notifications to work through Firebase messaging. Attempted multiple implementations but was unable to properly send notifications.

Completed: Edit and create event value checks.

Related issues: [#121](https://github.com/CMPUT301F24nachos/nachos-business/issues/121), [#74](https://github.com/CMPUT301F24nachos/nachos-business/issues/74), [#34](https://github.com/CMPUT301F24nachos/nachos-business/issues/34), [#29](https://github.com/CMPUT301F24nachos/nachos-business/issues/29), [#11](https://github.com/CMPUT301F24nachos/nachos-business/issues/11), [#75](https://github.com/CMPUT301F24nachos/nachos-business/issues/75), [#35](https://github.com/CMPUT301F24nachos/nachos-business/issues/35), [#8](https://github.com/CMPUT301F24nachos/nachos-business/issues/8), [#9](https://github.com/CMPUT301F24nachos/nachos-business/issues/9), [#25](https://github.com/CMPUT301F24nachos/nachos-business/issues/25), [#78](https://github.com/CMPUT301F24nachos/nachos-business/issues/78), [#79](https://github.com/CMPUT301F24nachos/nachos-business/issues/79), [#12](https://github.com/CMPUT301F24nachos/nachos-business/issues/12), [64](https://github.com/CMPUT301F24nachos/nachos-business/issues/64), [85](https://github.com/CMPUT301F24nachos/nachos-business/issues/85), [83](https://github.com/CMPUT301F24nachos/nachos-business/issues/83)

## Iteration 6 (Nov 28 - Dec 2) 
****Aaron****

Goal: bug fixes, UML diagram, merge conflicts.


**Ruchali**

Goal: Complete all admin features, [#38](https://github.com/CMPUT301F24nachos/nachos-business/issues/38), [#56](https://github.com/CMPUT301F24nachos/nachos-business/issues/56). Allow organizers and Admin to view event images. Get auto-gen images to show up in browse profile, fix delete button logic, add app check for admin or not. [#176](https://github.com/CMPUT301F24nachos/nachos-business/pull/176) & [#174](https://github.com/CMPUT301F24nachos/nachos-business/pull/174). Test cases for admin functionality. 

Goals Met:  Completed all Admin features and improvements, as well as added test cases. Goals Met.

****Umer****
Goals: Major merge conflicts causes issues in some of the image/poster upload/update code I had created before due to other features being implemented. Had to work on fixing them. Test event image upload and event creation due to changes in some of the code as part of new features added by other team members. Implement map that shows locations of users part of waitlist for events with geographical location checking enabled. Implementing UI testing for map and create/edit event posters.

Completed: All of them except for the UI testing.

****Raphael****

Goal: Complete the notification implementation and run tests on two devices with all cases (waitlist, invited, cancelled, etc.) and also implement a better way of toggling notifications to turn off or on. Also work on edge cases for the toggling notification and ensure all cases/errors are accounted for.
Ryan and I were able to completely implement and test fully functioning OS notifications that can be received based on the status of the entrant on the waitlist. The toggle notification was fully working and this was also tested as well. The possible errors that could occur when toggling notifications was accounted for such as: Spamming the toggle button back and forth, or toggling the notification but then backing out/closing the app. The toggle button stays in the status last left in rather than moving on its own.

Related issues: [#121](https://github.com/CMPUT301F24nachos/nachos-business/issues/121), [#74](https://github.com/CMPUT301F24nachos/nachos-business/issues/74), [#34](https://github.com/CMPUT301F24nachos/nachos-business/issues/34), [#29](https://github.com/CMPUT301F24nachos/nachos-business/issues/29), [#11](https://github.com/CMPUT301F24nachos/nachos-business/issues/11), [#75](https://github.com/CMPUT301F24nachos/nachos-business/issues/75), [#35](https://github.com/CMPUT301F24nachos/nachos-business/issues/35), [#8](https://github.com/CMPUT301F24nachos/nachos-business/issues/8), [#9](https://github.com/CMPUT301F24nachos/nachos-business/issues/9), [#25](https://github.com/CMPUT301F24nachos/nachos-business/issues/25), [#78](https://github.com/CMPUT301F24nachos/nachos-business/issues/78), [#79](https://github.com/CMPUT301F24nachos/nachos-business/issues/79), [#12](https://github.com/CMPUT301F24nachos/nachos-business/issues/12)


****Tim****

Goal: Add unit tests and ui tests for users and events.


Completed: All goals

****Ryan****

Goal: Implement notification logic by sending them to a list under the user in firebase and parsing through that list whenever the user clicks "Event Updates" on the dashboard. Also added additional class to UML.

Completed: All goals

Related issues: [#121](https://github.com/CMPUT301F24nachos/nachos-business/issues/121), [#74](https://github.com/CMPUT301F24nachos/nachos-business/issues/74), [#34](https://github.com/CMPUT301F24nachos/nachos-business/issues/34), [#29](https://github.com/CMPUT301F24nachos/nachos-business/issues/29), [#11](https://github.com/CMPUT301F24nachos/nachos-business/issues/11), [#75](https://github.com/CMPUT301F24nachos/nachos-business/issues/75), [#35](https://github.com/CMPUT301F24nachos/nachos-business/issues/35), [#8](https://github.com/CMPUT301F24nachos/nachos-business/issues/8), [#9](https://github.com/CMPUT301F24nachos/nachos-business/issues/9), [#25](https://github.com/CMPUT301F24nachos/nachos-business/issues/25), [#78](https://github.com/CMPUT301F24nachos/nachos-business/issues/78), [#79](https://github.com/CMPUT301F24nachos/nachos-business/issues/79), [#12](https://github.com/CMPUT301F24nachos/nachos-business/issues/12)
