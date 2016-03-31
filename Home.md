# **Welcome to the Pathology-Charges-Interface wiki!**

This wiki contains a brief overview of the Pathology Charges Interface, currently under development, by the main software developer George Thornton. 

## Background 

In September 2015, a work colleage of my Dad sent me email, asking me if I could develop a program for him. The program he wanted was a Pathology Charges Interface, to replace the one they use currently, in the Finance Department for Private Patients, at the Royal Free Hospital. 

My Client said this me, in his first email. "Storage is done for their details, the costs performed and details of those operations. It is important for the hospital to keep track of income from every one of these patients easily. 

The interface is called the Pathology Charges interface, as it deals with data sent from the Pathology department only. It is in fact one of many interfaces that are used by the finance department, each interface being specific to a particular type of treatment or test. For example, there is an interface for ‘Pharmacy’ as well. 

At the moment the process of importing the data files, which contain information inputted by the Doctors and then converting into a format recognisable by the Finance department is a long and tedious process, which makes it prone to error and omission. Moreover, the actual interface is a group of forms, queries and macros in Microsoft Access. This makes it quite unprofessional, especially for the Royal Free Hospital.". 

The data which the current program and the yet to be finished program deals with, is Patients Charges Data. 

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
