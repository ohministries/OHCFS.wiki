Welcome to the OHCFS wiki!

[Info on Python unit testing](http://www.blog.pythonlibrary.org/2011/03/09/python-102-an-intro-to-tdd-and-unittest/)

# Old Evernote Notes

Need help cleaning these up.

https://help.github.com/articles/github-flavored-markdown/

## Naming Convention

Variables: theName
Constants: THE_NAME
Table fields: theName
Table names: theName
Functions: theName
Classes: TheName

## Table Structure v2

Field types we can use: NULL, INTEGER, FLOAT, TEXT and BLOB. Use UTF8 for all text.

### vehicle

field      | type | null     | notes
-----------|------|----------|----------------------------------------------
vehicle_id | INT  | Not NULL | Primary key, auto-increment
name       | ???  | ???      | Do we need this?
make       | TEXT | NULL     | Wasn't sure which fields to make required \/
model      | TEXT | Not NULL |
year       | INT  | NULL     |
color      | TEXT | NULL     |
vin        | TEXT | NULL     |

### mileage_record

field             | type        | null     | notes
------------------|-------------|----------|----------------------------------------------
mileage_record_id | INT         | Not NULL | Primary key, auto-increment
vehicle_id        | INT	        | Not NULL | Foreign key
mileage           | FLOAT / INT | Not NULL | Which would be better? (Also, do we want them to simply record the current mileage, or do the calculation of mileage since last record? Giving the driver that extra step is probably not necessary.)
date              | INT         | Not NULL | Encode the date in some sort of absolute number?

### fuel_record

field             | type        | null     | notes
------------------|-------------|----------|----------------------------------------------
fuel_record_id    | INT         | Not NULL | Primary key, auto-increment
vehicle_id        | INT         | Not NULL | Foreign key
fuel_used	  | FLOAT / INT | Not NULL | Which would be better?
date              | INT         | Not NULL | Encode the date in some sort of absolute number?

expense
expense_id	INT	Not NULL	Primary key, auto-increment
paid_with	TEXT / INT	Not NULL	Might we want to query every transaction made with a credit card? If so, might be a good idea to give the user specified options, and encode their choice as an INT (cash = 1, credit = 2, personal = 3, etc)
type	TEXT/INT	Not NULL	Same consideration as above (food, gas, maintenance, misc, etc)
amount	FLOAT	Not NULL	
paid_to	TEXT	Not NULL	
date	INT	Not NULL	Encode the date in some sort of absolute number?
notes	TEXT	NULL	
purchaser	TEXT	Not NULL	Initials or full name

cash_on_hand_record
cash_on_hand_record_id	INT	Not NULL	Primary key, auto-increment
ones_total	INT	NULL	Should these be INT or FLOAT? \/
fives_total	INT	NULL	
tens_total	INT	NULL	
twenties_total	INT	NULL	
other_bills_total	INT	NULL	
coins_total	FLOAT	NULL	
checks_total	FLOAT	NULL	
pd_checks_total	FLOAT	NULL	How can these be cash-on-hand?
credit_card_total	FLOAT	NULL	How can credit card be cash-on-hand?
date	INT	Not NULL	Encode the date in some sort of absolute number?
accountant	TEXT	Not NULL	Initials or full name

bank_transaction (credit card / normal deposits)     
transaction_id	INT	Not NULL	Primary key, auto-incriment
type	TEXT/INT	Not NULL	Might we want to query every transaction made with a credit card? If so, might be a good idea to give the user specified options, and encode their choice as an INT (depositing physical money = 1, running credit card transactions = 2, etc)
date	INT	Not NULL	Encode the date in some sort of absolute number?
amount	FLOAT	Not NULL	
account_number	INT(4)	NULL	Last four digits to maintain security
actor	TEXT	Not NULL	Initials or full name; there has to be a better name for this field
Credit cards usually use a phone app + a swiper, processed immediately, all we have to do is report it at the end of the day
When we worked with HHEs, we used to have to fill out a form and mail it, then we totaled it as a banking transaction for credit cards

advance (also includes fines)
advance_id	INT	Not NULL	Primary key, auto-increment
amount	FLOAT	Not NULL	
student_id	INT	Not NULL	Foreign key
date	INT	Not NULL	Encode the date in some sort of absolute number?
Could just treat as an advance to make it more secure (could call both fines and advances, advances)

student
student_id	INT	Not NULL	Primary key, auto-increment
first_name	TEXT	Not NULL	
last_name	TEXT	NULL	Should we require this?

daily_student_record
daily_student_record_id	INT	Not NULL	Primary key, auto-increment
student_id	INT	Not NULL	Foreign key
checks_total	FLOAT	NULL	
pd_checks_total	FLOAT	NULL	
credit_card_total	FLOAT	NULL	
cash_total	INT	NULL	
coins_total	FLOAT	NULL	
leader	TEXT	Not NULL	Should we require these?
location	TEXT	Not NULL	Should we require these?
date	INT	Not NULL	Encode the date in some sort of absolute number?

book_sale_record
daily_student_record_id	INT	Not NULL	Foreign key, composite key piece 1
book_id	INT	Not NULL	Foreign key, composite key piece 2
quantity	INT	Not NULL	

inventory_record
inventory_record_id	INT	Not NULL	Primary key, auto-increment
book_id	INT	Not NULL	Foreign key
quantity	INT	Not NULL	

book
book_id	INT	Not NULL	Primary key, auto_increment
book_title	TEXT	Not NULL	
