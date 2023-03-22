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
## Borrowing
### [Checkout Location By Checkin Location](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/checkout%20location%20by%20checkin%20location%20.sql)
Identifies the check out and in location for each item returned in the past month.
### [Checkout Value](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/checkout%20value.sql)
Calculates the value of all items owned by your library checked out over the past month.
### [Checkout Location Metrics](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/checkout%20report%20by%20transaction%20location.sql)
Provides various performance metrics for checkouts over the prior month
### [Checkout: Unique Patron Count](https://github.com/Minuteman-Library-Network/SQL-Queries/commit/2ead92ea276708cdc51627accd71ff40f2d37ff4)
This report allows you to approximate how many individuals checked out materials at your library over the past month
### [Frequently Overdue Titles](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/frequently%20overdue%20titles.sql)
Identifies the most frequently overdue titles checked out at a library
### [On Time Checkins](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/on%20time%20checkins.sql)
Gathers stats for on time and overdue checkins for all items returned to a specified location in the past month
### [PType By Home Library](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/ptype%20by%20home%20library.sql)
Crosstab report providing the current count of patrons by ptype and their chosen home library
### [Renewals This Month](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/renewals%20this%20month.sql)
Counts renewals each day for the past month
## Fines
### [Daily Fines](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/daily%20fines.sql)
Gathers fine totals at a location for each day of the prior month
### [Fined / Blocked Patron Overview](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/Amount%20Owed%20_%20Blocked%20Patron%20Overview.sql)
Provides various metrics comparing blocked and non-blocked patrons at each location
## Geography
Produces data sets for use with building choropleth maps.  See [Patron Maps Repository](https://github.com/Minuteman-Library-Network/Patron-Maps) for further details.
### [Patrons By Geography](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/patrons%20by%20geography.sql)
Gathers various patron record statistics grouped on a choice of geography. Census options can be used to join results to census data.
### [Transactions By Transaction Location](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/transactions%20by%20transaction%20location%20and%20geography.sql)
Gathers circ transaction counts grouped on a choice of geography. Census options can be used to join results to census data
## Holds
### [Bib Holds Where Items Have Volumes](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/bib%20holds%20where%20items%20have%20volumes.sql)
Identifies bib-level holds where the hold should be placed on the item level instead.
### [Clear Holdshelf Report](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/clear%20holdshelf.sql)
Reproduces the clear holdshelf report after the holds have already been removed
### [False Holdshelf Status](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/false%20holdshelf%20status.sql)
Identifies items at your library with an incorrect status of on holdshelf.
### [Hold Age Overview](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/hold%20age%20overview.sql)
Provides a variety of metrics for estimating the current hold wait time for segments of the collection
### [Holds On Unavailable Titles](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/holds%20on%20unavailable%20titles.sql)
Identify holds placed for your library on non-requestable titles
### [Holds Soon to Expire](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/expiring%20holds.sql)
Identifies unfilled holds that are soon to expire
### [Item Hold Errors](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/Item%20hold%20errors.sql)
Identifies item level holds for review. Some holds should be transferred to bib level for better patron service.
### [Outstanding Holds](https://github.com/Minuteman-Library-Network/SQL-Queries/blob/master/Custom%20reports%20site/search%20holds.sql)
Provides information for outstanding holds, including details of items in transit and on the holdshelf
# Collections
# Create Lists
# Maintenance
# Raw Data
# Serials