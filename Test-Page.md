# 1. Introduction

## 1.1. Version Control

## 1.2. Overview

In this test plan document, the purpose is to test the functions of the Restaurant Reviews according to Geographical Location project according to the Software Requirement Specification (SRS) and Software Design Description (SDD) files that were uploaded in the CENG-407 project.

## 1.3. Scope

This test plan document has test cases for User Type Choice (Logged User and Anonymous User), Log-In (also for Logged User and Anonymous User), Commenting (Making Review and Comment, Give Rating), Showing Reviews and Filtering. Each of these functions will be detailed in this document.

## 1.4. Glossary

* LG – Login
* US – User
* GR – Give Review, Give Rate
* SR – Show Review
* RR – Rate Review
* FR – Filter Restaurant
* TF – Tag Filter

# 2. Features to be tested

# 3. Features not to be tested

# 4. Pass/Fail Criteria

If given function is handling the way it is detailed in Software Requirement Specification (SRS) and Software Design Description (SDD), then the function passes the test case; else the task fails. There might be some further time or performance constraints for certain tasks which are going to be detailed further.

## 4.1. Exit Criteria

In this document, “H” refers to Highest priority and “M” refers to Medium priority. If all the High (also called “H”) and Medium (also called “M”) priority cases are passed the product is considered to be successful. Optional priorities will be discussed later.

# 5. References


# 6.Test Cases

-Entered a valid Id and Password->Login Suscesful,Role is activated.
{

TC_ID:	LG.US01
Purpose:	Give user a role to use system.	
Requiment:	?
Priorty:	?
EstimatedTimeNeeded:	0-50 sec.
Dependency:		?
Setup:		Login Page should be open
Predecuse:
1)Press UserID column.
2)Enter valid MailAdress.
3)Press Password column and enter Password that matches with given address.
4)Click Sign In
5)User should have role and main page should be seen.

Cleanup:Logout

}
-Entered invalid Password for given Id-> Password is wrong for given Id.
{

TC_ID:	LG.US02
Purpose:	Give user a role to use system.	
Requiment:	?
Priorty:	?
EstimatedTimeNeeded:	0-50 sec.
Dependency:		?
Setup:		Login Page should be open
Predecuse:
1)Press UserID column.
2)Enter valid MailAdress.
3)Press Password column and enter Password that doesn'tmatches with given address.
4)Click Sign In
5)Screen should stay at login Screen and Error box should be seen at screen.

Cleanup:Logout

}

-Entered Wrong ID->Wrong Id.
{

TC_ID:	LG.US03
Purpose:	Give user a role to use system.	
Requiment:	?
Priorty:	?
EstimatedTimeNeeded:	0-50 sec.
Dependency:		?
Setup:		Login Page should be open
Predecuse:
1)Press UserID column.
2)Enter Invalid MailAdress.
3)Press Password column and enter random string.
4)Click Sign In
5)Screen should stay at login Screen and Error box should be seen at screen.

Cleanup:Logout

}

-Pressed login as Anonymous->Anonymous Open.
{

TC_ID:	LG.US04
Purpose:	Give user a role to use system.	
Requiment:	?
Priorty:	?
EstimatedTimeNeeded:	0-50 sec.
Dependency:		?
Setup:		Login Page should be open
Predecuse:
1)Press AnonymousLogIn.
2)MainPage should be seen but user shouln't give review to the restaurants.

Cleanup:Logout

}
*/
Yorum Kısmı;

-User clicsk show Reviews -> Reviews is shown on screen.
{

TC_ID:	GR.SR01
Purpose:	Show Reviews from database in user's mobile screen.	
Requiment:	?
Priorty:	?
EstimatedTimeNeeded:	0-50 sec.
Dependency:		?
Setup:		Reviews screen should be opened,Network should be connected.
Predecuse:
1)Click Show Reviews.
2)Compare Recived reviews with one in database.
3)They should match.

Cleanup:Logout

}
-User gives rate,Review->Points for Restaurant will recalculated,Reviews will be updated.
{

TC_ID:	GR.GR01
Purpose:	Change Avg points of Restaurant and new review.	
Requiment:	?
Priorty:	?
EstimatedTimeNeeded:	0-50 sec.
Dependency:		?
Setup:		Reviews screen should be opened,Network should be connected.
Predecuse:
1)Give a rate and review to restaurant.
2)Press Send Button.
3)Compare before and after Avg points of Restaurant(There should be change).
4)Check Database if Review is added to the database.
5)Check if reviews of other device's are changed.

Cleanup:Logout

}
-User Only gives rate ->Points for Restaurant will be recalculated,Reviews will stay the same.
{

TC_ID:	GR.GR02
Purpose:	Change Avg points of Restaurant but make sure Reviews stay the same.
Requiment:	?
Priorty:	?
EstimatedTimeNeeded:	0-50 sec.
Dependency:		?
Setup:		Reviews screen should be opened,Network should be connected.
Predecuse:
1)Give a rate to restaurant.
2)Press Send Button.
3)Compare before and after Avg points of Restaurant(There should be change).
4)Check Database if Review is added to the database(it shouldn't be added).
5)Check if reviews of other device's are changed(There should be no change).

Cleanup:Logout

}
-User Gives another review pos or neg point->Points for that review will be calculated if
					     Negative point is more than positive than review will be
					     Deleted.

{

TC_ID:	GR.RR01
Purpose:	Control if review is gong to be deleted or not.
Requiment:	?
Priorty:	?
EstimatedTimeNeeded:	0-50 sec.
Dependency:		?
Setup:		Reviews screen should be opened,Network should be connected.
Predecuse:
1)Give neg point to particular review until total points are -10.
2)That Review should be deleted from database.

Cleanup:Logout

}
Filtreleme kısmı;
-When Tagged search is done->Only Restaurants with given tags will be shown
{

TC_ID:	FR.TF01
Purpose:	Make sure to show the correct Restaurant.
Requiment:	?
Priorty:	?
EstimatedTimeNeeded:	0-50 sec.
Dependency:		?
Setup:		Search page should be open,Network should be connected,Gps should be active.
Predecuse:
1)Select Tags.
2)Press Search Button.
3)Check results if there is that tags or not.
4)Check from database if there is any more restaurant that matches that tags but doesn't shown.

Cleanup:Logout

}