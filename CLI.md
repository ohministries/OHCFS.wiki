# CLI Notes

ohcfs add 
- Date
- Student
- Leader
- Cash
- Checks
- PD checks
- CC
- Coins
- Cooking school
- Stop smoking
- Revelation seminar
- Bible studies

-----

    ohcfs topsheet add today john joe
    Cash? 20
    Checks? 57
    PD checks? 12
    CC? 80
    Coins? 2.75
    Cooking school? 3
    Stop smoking? 5
    Revelation seminar? 1
    Bible studies? 2
    
    Please confirm:
    
    Student: John Doe
    Leader: Joe Doe
    
    Cash = 20
    Checks = 57
    PD checks = 12
    CC = 80 
    Coins = 2.75
    Total donations = 181.75
    
    Cooking school = 3
    Stop smoking = 5
    Revelation seminar = 1
    Bible studies = 2
    Total respondents = 11
    
    Confirm? Y/N y

-----

    ohcfs topsheet add jos joh
    Which student are you referencing?
    
    1 Josh Doe
    2 Josiah Doe
    3 Joshua Doe
    
    Student: 1

[carrys on...]

-----

    ohcfs topsheet report student=Jon
    
    Week 1  | Donations
    --------|----------
    Sunday  | $ 50
    Monday  | $ 50
    Tuesday | $ 50

[etc ...]

-----

    ohcfs topsheet report date=9/17/2015
    
    Student | Donations
    --------|-----------
    John    | $ 50
    Josh    | $ 50
    Joe     | $ 50
    
    Total Received = ...
    Total Donations = ...
    Difference = ...

-----

    ohcfs student add John Doe

    ohcfs student list
    
    1 John Doe

-----

    ohcfs leader add Joe Doe

-----

    ohcfs correct
    
    Total Recevied  | $ 54.00
    Total Donations | $ 58.00
    Difference      | - $ 4.00

[Only asks to double-check possible error areas]

    1's = $ 37. Confirm? Y/N y
    2's = $0. Confirm? Y/N y
    Checks = $77. Confirm? Y/N y
    PD checks = $32. Confirm? Y/N y
    CCs = $54. Confirm? Y/N y
    Topsheets = $537. Confirm? Y/N n
    Topsheets corrected: $533
    
    Total Recevied  | $ 54.00
    Total Donations | $ 54.00
    Difference      | $ 0.00
    
    No correction necessary.
