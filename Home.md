# Ionic – Summer Internship @ Umun Tech 
## Mid Training Test

### Topics Covered:
_Promise, ngModel, ngIf, ngFor, For/While Loops, Functions, Classes, Variables, DTO/model, If Conditions, Switch Cases, Recursion, Objects, try/catch, pages, modal, JSON_

#### Code an application that should satisfy the given needs. You are free to use stack over flow. But you shall not communicate with fellow trainees during the test.

Max Time: 4 hours | Max Marks: 50

1.	When user opens the application. He is greeted with a login screen. And a button to register. The page should be presentable. [10]
2.	When register button is clicked. A modal is opened. [2]
3.	In the modal, users should enter 
i.	Full Name (only characters no numeric or special, length 3-25) [3]
ii.	Phone number (only numeric, 10 digits) [2]
iii.	Choose gender from list ([male, female, other]) [2]
iv.	Password (length 4-20) [2]
v.	On submitting from register, all the validations (given in brackets) should be done using a promise. And if you are not able to do that with promise use try/catch. If you don’t know try/catch do it with if else. [4]
vi.	If the data validates, close modal, show alert of successful registration [1]
vii.	The data should be stored in local storage. [2]
viii.	If the data does not validate show alert with error [1]
4.	After registering, user can enter his phone number and password to login
i.	If this data matches any of stored data
a.	User should be directed to home page [3]
b.	An icon should display male or female according to user’s gender [1]
c.	User’s name should be displayed on home page [1]
d.	Beneath that, display list of all registered users  [10]
e.	The list of users should be sorted in alphabetical order with their names. Sorting should be done using for loop. If you cannot do that, use in built sort function. [5]
ii.	If login data is invalid show alert [1]
