## *In-Development*
**Version**: v0.4.2.0

**Date**: In-Progress
#### Notes:
### General
* Apply truly flexible product-search functionality that can use H-Code, P-Code or Product Name

### Databases
* Eliminated "Append, "regen all" and "update all" functions, as well as "customer DB" and "referral DB"  *Complete*
* Added "Add Rows" and "Update Columns" functions *Complete*
* Small UI adjustments *Complete*
* Allow for date-range export of Databases *Complete*
* Allow for JSON (pickled) and Pickle (as dataframe) exports *Complete*

### Cafe24 Manager
* New module added called Cafe24 Manager, allowing users to directly interact with Cafe24 API and use data to update
databases *Complete*

### Analysis Page/Graph/Data Table

### Query Panel/Queries
* Implement quick-setting of event dates in Query Date Data Filters 
* For aggregation-type, add options for "MIN", and "MAX" 
* Allow data-filter of phone numbers *Complete*
* Include "count_of_orders" breakdown in Revenue By Order metric *Complete*
* Include "count_of_orders" breakdown in Order Size metric *Complete*

### Product Viewer

### Settingsmanager

### Multigrapher
* Allow Export of Multigraph update results in table form 

### Bug Fixes

### Back-End
* Refactor settingsmanager to work with basic objects (dict, list, booleans) at its core, rather than tkinter StVars. 
* Refactoring and simplification of DBManager back-end, "exceltodataframe" module deprecated *COMPLETE*
* Move engines from AppWidget module to their respective widget modules *COMPLETE*

### Misc.

-----------
## *Latest Release*
**Version**: v0.4.1.0
**Date**: 2018/10/08
#### Notes:

**Databases, New and Changes**
* ODB now has an order_count column (cancelled orders are ignored)
* Renew Product Database using code master_file 

**Major UX Implementations**

**Minor UX Features**
* Improved titling system for graphs and tables
* Users can now enter an endless number of product codes and categories as data_filters when applicable.
* Allow user to open Cafe24 "search page" via ProductViewer entry box. 
* Users can now edit list of numbers to be ignored when presenting order_count data (Count of Orders, Breakdown by Customer's Nth Order).
* Limit of N Breakdown option has been increased to 20.
* Rewrite settings descriptions
* Delete buttons added for Events and Ignore Phone Numbers lists in Settingsmanager

**Queries**
* Count of Cancels by Item Query Added
* For Count of Orders breakdown "Customer's Nth Order", N Breakdowns is now applied
* Allow user to choose whether to use the same breakdown list for comparisons, or for the app to generate a new list 

**Bug Fixes**
* Korean text in graph legend, graph annotations and event labels will no longer display as glitched "boxes"
* Vertical scrollbar is no longer invisible in AnalysisPage Datatable
* Results in Datatable are now aligned to the right for better readability 
* Consider refactoring of "events viewer" in settingsmanager to a separate class.

**Back-End**
* Completely eliminate usage of ini file for user-editable settings, and convert to a pickle file like pagepresets. This should make code more readable, and most importantly allow Korean characters for events, and other settings. 
* Rewrite all widget internal config keys back to underscored style
* Move setdatesonload setting to querypanel