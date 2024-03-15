[Collection of queries](https://github.com/Minuteman-Library-Network/SQL-Queries/tree/master/Misc%20Queries/Acquisitions) designed for assisting with various acquisitions tasks such as working with funds, vendor and order records.

Additional acquisitions queries, designed for use with our on demand report site, can be [found here](https://github.com/Minuteman-Library-Network/SQL-Queries/wiki/Report-Builder#acquisitions).

***
# Funds
### [Encumbrances_Actual By Fund](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/encumbrances%20(actual)%20by%20fund.sql)
Retrieves the total encumbrance for each fund, based solely on open order records
### [Funds With Negative Encumbrances](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/funds%20with%20negative%20encumbrances.sql)
Find all funds in the network with an encumbrance that originated in a prior fiscal year
### [Manual Fund Adjustments](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/manual%20fund%20adjustments.sql)
Searches the payment history file for manual fund adjustments within an accounting unit

# Invoices
### [Invoice Line items](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/invoice%20line%20items.sql)
Retrieves line items for each invoice paid during a set date range for an accounting unit
### [X-Order Finder](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/x-order%20finder.sql)
Finds entries for x-order records on invoices

# Order Records
### [Annual Order Purge](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/annual%20order%20purge.sql)
Use to identify order records to be deleted annually Each August we clear out orders that were completed more than two full fiscal years ago
### [Completed Order Count By Location](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/completed%20order%20count%20by%20loc.sql)
Counts the number of paid or cancelled orders in each location created in prior fiscal years.
### [Bibs with Multiple Orders](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/bibs%20with%20multiple%20orders.sql)
Identifies frequently ordered titles
### [Locked Order Records](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/locked%20order%20records.sql)
Find locked order records
### [Orders On Hold](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/orders%20on%20hold.sql)
Retrieves order records with an on hold status across all accounting units
### [Order Records Without Grids](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/order%20records%20without%20grids.sql)
identifies order records across accounting units that lack a location code, and which were likely downloaded from a vendor without applying a grid.
Assumes records without location codes are the marker of this behavior, typically this would also be true of vendor and fund codes.
### [Sent Order Errors](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/sent%20order%20errors.sql)
Identifies order records that were ftp'd multiple times or not at al but are associated with an EDIFACT enabled vendor.

# Payments
### [Amount Spent Per Scat](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/amount%20spent%20per%20scat.sql)
Used to gather the amount spent on items broken down by scat code.  Highly imperfect totals due to lack of direct connection between items and orders.
### [Standing Order Paid Fields](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/standing%20order%20paid%20fields.sql)
Gathers paid field data for open standing orders.  Sorted by record number to quickly identify titles with multiple payments

# Vendors
### [Annual Cost Increase Percentage By Vendor](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/annual%20cost%20increase%20percentage%20by%20vendor.sql)
Attempts to calculate the annual percentage increase for the costs associated with each vendor, based on invoice paid data
### [Edifact Usage](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/edifact%20usage.sql)
Identifies which libraries/accounting units have configured a vendor for edifact ordering and lists out the relevant vendor codes for each
### [Edifact Vendor Setup](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/Acquisitions/edifact%20vendor%20setup.sql)
Pulls vendor records set to be used with edifact ordering and lists the account and note2 fields for a quick review of the setup across libraries.