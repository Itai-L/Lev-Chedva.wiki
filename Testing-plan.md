Testing Use Cases
| Test ID | Test Description|Pre-Conditions|Test Steps|Test Data|Expected Results|Actual Results|Pass/Fail|
| --| ------------- |------------------|----------|---------|----------------|--------------|-----|
| 0| Sign Up |none|Sign up page->Firebase auth successful->voluneer data signup |Email, Password,Personal details|auth user created, personal data saved to database|auth user created, personal data saved to database|Pass
| 1| Log in   |Existing user| Log in Steps-> successfully logged in- show volunteer dasboard|Email,Password| user logged into the correct dashboard and data retrieved.| user logged into the correct dashboard and data retrieved| Pass
| 2| Donate|none| donate application screen->fill form->submit|Personal details|Manager see's the application in the manger panel| the application shows in the manger panel|Pass
| 3| Borrow|none| borrow application screen->fill form->submit|Personal details|Manager see's the application in the manger panel| the application shows in the manger panel|Pass
| 4| Add item to inventory|manfer permissions|Manger Panel->Inventory->add new item->fill the form->submit|Item details|Item registerd correctly to the inventory and database| Item is shown correctly in database and inventory|Pass
| 5| Take Event|Volunteer permissions,existing open events|Volunteer dashboard->Open Events->choose an event->take event|no data|event is removed from the open events list and registerd to the volunteer.| Event is removed from the open events list and in shown in the volunteer evants panel |Pass
| 6| Lending an Item|existing item in inventory with count >0, Manager Permissions| Manager Panel->Lend Item->enter categorial number-> fill details ->submit|items details| items count reduced from from overall quantity of item in inventory & successfully registerd in the borrowed items panel| items count is reduced correctly and thr correct data appears in the borrowed items|Pass
| 7|Return Item|Manger permissions, item was borrowed|Manager Panel-> return item-> item's categorial number/borrower id->fill details ->submit|items details|item added back to inventory with the correct count| item is removed from borrowed items list and returned to inventory with correct count|pass
| 8| Future Resarvations| existing item in inventory with count >0, Manager Permissions|Manager Panel->reserve-> categorial number-> fill details->submit|items details|item correctly registerd to reserved items & items reserved quantity correctly updated|items details|item correctly registerd to reserved items & items reserved quantity correctly updated|Pass
| 9| Open transport event|
| 10| View Vulenteers|
