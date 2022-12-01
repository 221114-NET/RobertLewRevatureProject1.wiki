## Functions
- Register()
	- check if email address exists in db
	- regex on email for string+@+domain
	- regex on pw for 12 char, digit 0-9, special char
	- create employee object with input data (FName, LName, email, pw)
	- write employee to db
- Login()
	- check if email + password combo exists in db
- SubmitTicket()
	- create Expense Report obj with user inputed Type, Amount, and Description
		- User is Employee Creator
	- add to ER queue
	- write ticket to db
- ApproveReject()
	- check if employee IsManager
	- check if ER status is "pending"
		- change status to approved or rejected
	- remove from queue
- ViewQueue()
	- check if manager
		- can view whole queue
	- if not
		- can view ERs matching employee calling
			- filter by status
- ChangeToManager()
	- if manager
		- if employee to be changed not a manager
			- change other employee to manager
- ChangeToEmployee()
	- if manager
		- if employee to be changed is manager
			- change other manager to employee
- ChangeInfo(string firstName)
	FName = firstName
- ChangeInfo(string lastName)
	LName = lastName
- ChangeInfo(string newEmail)
	Email = newEmail
- ChangeInfo(string pw)
	Password = pw

## Tests
- Register employee
	- CASES:
		- correct email format
		- correct pw format
		- incorrect email format
		- incorrect pw format (too short, no digit, no special char)
- Login
	- CASES:
		- exists
		- doesn't exist
- Submit Ticket
	- All fields filled
- Approve/Reject
	- CASES:
		- Employee is manager
			- Approved
				- Remove from queue
			- Rejected
				- Remove from queue
		- Employee is NOT manager
- View Queue
	- CASES:
		- As manager
			- View whole queue
		- As employee
			- View their created ERs
				- Filter by approved/rejected
- Change to Manager
	- CASES:
		- As manager
			- if employee not self nor manager -> change to manager
			- if self or already manager -> error
		- Not manager
			- error
- Change to Employee
	- CASES:
		- As manager
			- if employee not self nor employee -> change to employee
			- if self or already not manager -> error
		- Not manager
			- error

___
## Testing
- Arrange
	- set up variables
- Act
	- run method
- Assert
	- test result vs expected