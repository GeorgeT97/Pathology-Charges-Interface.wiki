# **Welcome to the Pathology-Charges-Interface wiki!**

This wiki contains a brief overview of the Pathology Charges Interface, currently under development, by the main software developer George Thornton. 

## Background 

In September 2015, a work colleage of my Dad sent me email, asking me if I could develop a program for him. The program he wanted was a Pathology Charges Interface, to replace the one they use currently, in the Finance Department for Private Patients, at the Royal Free Hospital. 

## Program Features 
1- Import New Charges Data 
2- Re-Process Charges Records 
3- Validate Charges Data 
4] Update PAS Numbers 
5- Email Today's Validation Errors 
6- Maintain file locations 
7- Maintain Chargeable Items and Source Locations 
## Data Involved 
The database is named the 'Pathology Charges Database'. It contains the following tables: 
- Users 
- UserType 
- PatientChargeSet 
- Charge 
- ChargeableItem 
- SourceLocation 
- Validation Errors 

## Problems experienced 
Two of the features don't function fully. I have tried for weeks, in trying different code and editing my existing code, to try and get it working, but without success. The two features referred to are: 

1- Import New Charges Data 
2- Re-Process Charges Records 

I have identified what type of problem it is though. The problem is with the cross-table **SQL querying**. 
