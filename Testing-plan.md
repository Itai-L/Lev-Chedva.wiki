# UI Tier
| Test ID | Test Description|Pre-Conditions|Test Steps|Test Data|Expected Results|Actual Results|Pass/Fail|
| ------| ------------- |------------------|----------|---------|----------------|--------------|---------|
| 0| Sign Up |none|Sign up page->Firebase auth successful->voluneer data signup |Email, Password,Personal details|auth user created, personal data saved to database|auth user created, personal data saved to database|Pass
| 1| Log in   |Existing user| Log in Steps-> successfully logged in- show volunteer dasboard|Email,Password| user logged into the correct dashboard and data retrieved.| user logged into the correct dashboard and data retrieved| Pass
| 2| Donate||none| donate application screen->fill form->submit|Personal details|Manager see's the application in the manger panel| the application shows in the manger panel|Pass
| 3| Borrow|
| 4| Contact|
| 5| Take Event|
| 6| View volunteer events|
| 7| User Settings|
| 8| View borrowed Items|
| 9| Open transport event|
| 10| View Vulenteers|
