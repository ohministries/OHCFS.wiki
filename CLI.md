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

    ohcfs topsheet add today nathan chris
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
    
    Student: Nathan Arthur
    Leader: Chris Miller
    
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

    ohcfs topsheet add nat chris
    Which student are you referencing?
    
    1 Nathan Arthur
    2 Natasha Brown
    3 Nathalie Cordova
    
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
    Nathan  | $ 50
    Teresa  | $ 50
    Duncan  | $ 50
    
    Total Received = ...
    Total Donations = ...
    Difference = ...

-----

    ohcfs student add Nathan Arthur

    ohcfs student list
    
    1 Nathan Arthur

-----

    ohcfs leader add Chris Miller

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
