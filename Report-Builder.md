Queries presented here are designed for use within Minuteman's Report Builder, a canned report tool incorporated into our staff only site.

Reports can be run on demand by staff using a variety of predefined filters.  Most of these queries are passed parameters as these filtering options, which can be identified by variable names within {{}}.  Look in the comments within each query for possible values.
***
# Acquisitions
### [Fund Encumbrance Audit](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/fund%20encumbrance%20audit.sql)
Compares fund encumbrances to the encumbrance total of all open orders for each fund.
### [Fund Expenditure Audit](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/fund%20expenditure%20audit.sql)
Compares fund expenditures to the expenditure total from paid invoices for each fund.
### [Fund Summary](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/fund%20summary.sql)
Reproduces Fund report from Sierra with calculations for current spending percentages.
### [Open Orders](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/open%20orders.sql)
Identifies all open order records that are currently contributing to your encumbrance total
### [Orders Paid Without Invoices](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/orders%20marked%20paid%20without%20invoices.sql)
Identifies order records that have been manually given a status of paid without an expenditure being made against its fund.
### [Orphaned Order Records](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/orphaned%20order%20records.sql)
Identifies Paid orders attached to full bib records that lack items.
### [Payments By Holdings](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/payments%20by%20holdings.sql)
Provides rough estimates for the amount paid and the cost per circ for various segments of the library's collection
### [Sent Order Errors](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/sent%20order%20errors.sql)
Identifies order records that were sent to a vendor multiple times or never sent at all.
### [Subfund Summary](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/subfund%20summary.sql)
Gathers the current expenditure and encumbrance totals for each subfund
### [Vendor Statistics](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/vendor%20stats.sql)
Gathers various statistics such as copies ordered, avg prices and shipping time for each vendor
### [X Order Finder](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/x-order%20finder.sql)
Retrieves data for x-orders on invoices.
# Admin
### [Cancelled Hold Lookup](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/cancelled%20hold%20lookup.sql)
Search the cancelled hold table by item barcode and cancellation date
### [Circ Transaction Lookup](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/circ_trans%20lookup.sql)
Lookup bib, item, patron, and transaction data from the circ_trans table
### [Holdshelf Patron Info](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/holdshelf%20patron%20info.sql)
Lists information for contacting patrons with items on the holdshelf at a location.
### [Record Templates In Use](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/record%20templates%20in%20use.sql)
Query identifies which records templates are currently in use and how many logins have each one set as a preferred template
### [Scat Table Approximator](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/scat%20table%20approximator.sql)
Report attempts to produce an in use scat table (icode1) by finding the most commonly used call # range and itype among items using each value
### [User Settings](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Misc%20Queries/System%20Administration/user%20settings.sql)
Identifies which optional settings are used by each login for selected settings.
# Circulation
# Collections
# Create Lists
# Maintenance
# Raw Data
# Serials