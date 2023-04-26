Collection of queries used for generating annual report and compiling statistics for ARIS.

***
# Aris
### [Aris Holdings Count](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/aris%20holdings%20count.sql)
Gathers current holdings by ARIS category for a specified library determined by Agency code.
### [Aris Holdings Count By Itype](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/aris%20holdings%20count%20by%20itype.sql)
ARIS categories are defined by itypes. 
### [Aris Holdings Count By Mat Type and Location](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/aris%20holdings%20count%20version%202.sql)
Gathers current holdings by ARIS category for a specified library determined by Agency code. Categories are defined by Mat Type and location codes.
### [Holdings Profile](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/holdings%20profile%20v2.sql)
Crosstab report of item types and location codes, with ARIS categories for each itype.

# Holdings
### [Holdings By Status](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/holdings%20by%20status.sql)
Gathers a count of holdings in each location, subdivided by status.
### [Holdings Summary](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/holdings%20summary.sql)
Count of items held by each building location.
### [Items Added Location By Itype](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/items%20added%20loc%20by%20itype%20old.sql)
Count of items created in the past year, for each combination of location code and itype.
### [Items Added Location By Itype Crosstab](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/items%20added%20loc%20by%20itype.sql)
Crosstab version of Items Added Location By Itype.
### [Items Added Summary](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/items%20added%20summary.sql)
Count of items added by each library in the past year, excluding specified itypes.

# Patrons
### [Patron Count by Barcode Prefix](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/patron%20count%20by%20barcode%20prefix.sql)
Provides counts of Active, New, and total patrons associated with each library, using barcode prefix to determine the card issuing library.
### [Patron Count by Ptype](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/patron%20count%20by%20ptype.sql)
Provides counts of Active, New, and total patrons for each Ptype.

# Miscellaneous
### [Record Count](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Annual%20Reports/record%20count.sql)
Provides the current total number of records for each record type within Sierra.