## Changelog

### **Version**: v0.4.1.0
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

### **Version**: v0.4.0.0
**Release Date**: 2018/10/03
#### Notes:

**Databases, New and Changes**
* "pc_or_mobile_platform" and Product DB columns added into Order Generation

**Major UX Implementations**
* Complete re-make of QueryPanel to accommodate for much more flexible and open data retrieval. New features include:
    - Data can now be aggregated into chunks of up to 365 days and represented as Average or Sum
    - Daily Data can be represented as Sum, Average or Percentages
    - Metric Data can now have options such as "Net Revenue" or  "Original Revenue"  
    - Source data can now be filtered with options such as "Category" or "Platform"
    - Data can be broken down into groupings such as "Top N Products" or "Device"
    - The number of groupings for certain breakdowns can be changed (up to 10)

**Minor UX Features**
* Data points on graph now have data annotations on hover showing line_title, value and date. 
* Allow adding, editing and deleting of events
* Users can toggle whether or not they wish to show event highlights on graphs
* Setting added for automatic opening of Excels when exporting data to Excel.
* Allow users to force y-axis range from 0 (or a custom point)
* Added mouse-over descriptions to settings

**Queries**
* Overhaul of AnalysisPage means all previous queries are now "gone", replaced with a new system.

**Known Bugs**

**Back-End**
* Too many changes to list here.

### **Version**: v0.3.0.0
**Release Date**: 2018/09/12

#### Notes:

**Databases, New and Changes**
* Change DB generation from folder selection to single/multiple file selection.
* Change Order DB to pull cancel_status and respective queries. 

**Major UX Implementations**
* MULTIGRAPHER implemented, allowing users to preset searches for future use. Users can save up to four "searches"/graphs
per preset "page", with further options to rename, delete or rearrange slots and pages. 
* In Product Viewer page, allow search by terms other than product-code 
* When user opens calendar, move to month of current selection 

**Minor UX Features**
* Allow user to rewrite graph's title
* Allow user to choose linestyle of graph
* Allow user to clear all queries from an axis panels.

**Queries**

**Known Bugs**

**Back-End**
* Factor out controlpanel into either AnalysisPage, or Query Panel, with controlpanel widgets converted to classes.
* Create generic pop-up class 
* Create parent class for all project widgets (note: should integrate above popup class) 

### **Version**: v0.2.10.7

**Release Date**: 2018/07/22

#### Notes:

**Databases, New and Changes**
 - Customer DB

**Major UX Implementations**
 - Implement proper inputs for setting (date selector, folder selector) and validation for Settings page 
 - Allow users to export an Excel of customers who purchased a product in Product Viewer.

**Minor UX Features**
 - If user changes default colors in settings, automatically change the colors in AnalysisPage
 - For settings page, make it clear what "section" each setting belongs to
 - Represent available queries in alphabetical order
 - Minor adjustments to search layout

**Known Bugs**

**Back-End**
 - Comprehensive coverage of debug logging

### **Release Version**: v0.2.10.0

Release Date: 2018/07/03

#### Notes:

**Major UX Implementations**
 - Allow user to mirror queries from same period X days back
	 - For example, if user searches for total orders from June 6th to June 10th, user may request to add a "mirror" of total_orders from
(June 6th minus X Days) to (June 10th minus X Days)

**Minor UX Features**
 - Product Code filter now uses a checkbutton to toggle using the filter. Queries will automatically update and be disabled if the query cannot handle filtering by product
 - Raise error if date range is beyond available data
 - Proper naming of queries (e.g. average_order_size => Average Order Size")

**Known Bugs**
 - Mis-alignment of dates when mixing certain queries together in the same search.
 - Some searches using both axes do not appear properly in data table
 - Fixed same colors being defaults for both axis
 - Auto-search on Query Change not working 
 - Fixed color-chooser not working

-----


### **Release Version**: v0.2.9.6

**Release Date**: 2018/06/29

#### Notes:
**Major UX Implementations**
 - Analysis Page control panel has been overhauled with new UX/UI, and also paves way for
 upcoming "mirror comparison" feature. 

**Minor UX Features**
 - When user downloads DB from online, progress bar is now shown
----------
### **Release Version**: v0.2.9.5
**Release Date**: 2018/06/27

#### Notes:
**Major UX Implementations**
 - Settingsmanager now enables live update of user's settings such as export directory
 
**Minor UX Features**
 - Color choices no longer "reset" when changing metrics or scopes
 - Settingsmanager now enables live update of user's settings such as export directory
 
**Back-End**
 - Full refactoring and implementation of a 'M-VC' framework for project's widgets. Future phase will separate the View and Controller to become fully
 'M-V-C"-like. 

# Changelog (OLD)

6/21/2018 to 6/27/2018 - v0.2.9.1 to v0.2.9.5
----------------------------------------
 - Full refactoring and implementation of a 'M-VC' framework for project's widgets. Future phase will separate the View and Controller to become fully 'M-V-C"-like. 
 - Color choices no longer "reset" when changing metrics or scopes
 - Settingsmanager now enables live update of user's settings such as export directory

6/12/2018 - v0.2.9.0
----------------------------------------
 - Continuing from changes mades in v0.2.8.0, Datahubframe has been refactored further. Similarly, it will now generate Database Menu options and statuses dynamically, allowing new DBs to be added at any time. 
 - Fixed bug where app ignored column of source Excel if the header was ALREADY translated to the correct English. If the header is incorrect in English, it is ignored as usual. 
 - Settings can now be configured via the Settings page or via direct editing of the text .ini file. 
 - Fixed bugs related to online database downloading.

6/8/2018 - v0.2.8.1
----------------------------------------
 - Notebook tabs can now be traversed using ctrl-tab and shift-tab
 - Fixed bug caused by yesterday's change from filling "blank" data-points with "NOVALUE" rather than 0. This caused error when adding revenues together because it was adding "integer" + "string ('NOVALUE')". As a result, DBs have beenr everted to using 0 to represent a blank cell though I don't like it personally. 
 - Fixed bug where queries with very small y-axis ranges were displaying as repeated integers instead of partial decimals. This was caused by a previous addition where we converted labels to be comma-separated (e.g. 3000 -> 3,000)

6/7/2018 - v0.2.8.0
----------------------------------------
 - DatahubFrame functions related to generation of DBs have been separated to be more modular, and externalized to etdf module (includes minor changes to DB config data structures)
 - Append data to Excel finally integrated!
 - Changed value to fill error/blank cells from "0" to "NOVALUE" string
 - Fixed bug that caused orders, returns and cancels to be totaled together creating the same set of data for all 3 lines
 - Fixed bug where secondary y-axis was not aligning properly when lowest value was <= 0
 - Fixed bug where the default colors for both axes were the same
 - Very basic logger module implemented

6/5/2018 - v0.2.7.0
----------------------------------------
 - Product DB completed
 - Y-Axis labels are now be comma separated for figures above 999
 - Data Manager now allows export in sqlite format
 - Data Manager now displays status for Product DB and all statuses will now color green if loading is safe, and red if an error has been encountered
 - User will now be alerted by pop-up window if a product code does not exist in Product DB
 - Header references has been separated from config.py and will be a .cfg file in future
 - App can now intake Sellmate Order, Cancel,and Shipping Excels. The remaining excel types will available in v0.2.8

6/4/2018 - v0.2.6.1
----------------------------------------
 - Fixed bug where databases were not exporting
 - Fixed bug where some queries were missing a data point 
 - Product DB prepared
 - Product Viewer Page created

5/31/2018 - v0.2.6.0
----------------------------------------
 - AnalysisFrame refactored, and ConsolePanedWindow externalized
 - GraphFrame externalized
 - Minor changed to legend placement
 - Configurations split into back-end and front-end options
 - Settings page now displays front-end configuration

5/30/2018 - v0.2.5.2
----------------------------------------
 - Because it is essentially impossible to "hold the y-axis" range when changing scopes and/or metrics, the "Hold Y-Axis" toggle will now switch off automatically if the metric or scope is changed in any panel
 - App now starts up on default maximized with some UI elements expanding accordingly

5/29/2018 to 5/31/2018 - v0.2.5.1
----------------------------------------
 - Line color menu updated from menu of text to full-fledged color picker with colored backgrounds. 
 - To prevent user from "re-enabling" a panel if it should be disabled, disabling a panel now disables the Scope and Metric menus too
 - In addition, the Scope and Metric menus can no longer be "written" in.

5/25/2018 - v0.2.5.0
----------------------------------------
 - Completed first phase of queries refactoring
 - Autosearch queries is now fixed
 - Converted all possible UI widgets to newer ttk from tk. 
 - Color options for individual queries now available.

5/24/2018 - v0.2.4.3
----------------------------------------
 - Export Graph function complete, also uses autoname_exports attribute
 - Dataframe databases are now datetime and fillna(0) sanitized at end of exceltodata generation.
 - Fixed bug where some queries produced one less day of data than others
 - New "top ten" metrics show top products by order qty and return qty.

5/22/2018  - v0.2.4.1
----------------------------------------
 - Orders by App queries added
 - Queries partially refactored
 - Begun work on the Product Rankings scope

5/21/2018 v0.2.4
----------------------------------------
 - TwinAxis plotting completed for new page design
 - Y-Limit Lock,Auto-query,Data-table, export re-integrated
 - Graph will no longer go below 0 in y-axis
 - If metric for one panel disallows second-axis, the other panel will disable
 - If all queries are disabled for a panel, it will be ignored

5/20/2018 v0.2.3.3
----------------------------------------
 - Some queries complete. Console can now handle metrics with multiple queries, queries of bar graphs, graphs with multiple lines per axis
 - _update_plot() rewritten to allow for dynamic (and unknown) number of lines per axis, including color changer. 
 - AxisPanel class created to enable multiple Axis-panels, or in this case, strictly 2 panels for the 2 axes on the graph. 

5/19/2018 v0.2.3.2
----------------------------------------
 - Changed constants to cfg, and moved all GUI-related init. constants to it as well. 
 - Interface and Consoles rewritten for new model.  

5/16/2018 + 5/18/2018 v0.2.3.1
----------------------------------------
 - Added ability to "hold" the y-axis limits when you skip dates, so that you can more easily compare between periods of time. 
 - Moving DB Append functionality to a back-end issue, because we will not be allowing users to "generate" dbs in the future, because it will be made by a specific person and hosted online


5/14/2018 - v0.2.3.0a
----------------------------------------
 - Added basic data-table to console of AnalysisFrame
 - DB files (as a pickled dict) can now be pulled from the github repository as an "online" option to load DBs, or offline as normal.
 - Loading DB files offline now has a file selector so that DBs can be stored anywhere. Similarly, loading Excel files can be done by a folder selector. 
 - Exporting DBs and search results uses file dialog to name and save dbs.


5/11/2018 - v0.2.2.0a
----------------------------------------
 - Added monthly traversal to console, and the traversal functions are simplified to single function ._skip_calendars(int)
 - Some minor UI adjustments to console
 - Added option to instantly search when query is changed.
 - Deleted width specifications in AnalysisPage.mainframe and .notebook init 
 - Added ability to export current search results into Excel format.
 - Auto-search on query change will now apply to all pages when changed on one page
 - DBs now export Excel format, and into a sub-folder called "Databases"
 - Fixed issue in Logistics Queries regarding data types of dates in Indexes

5/10/2018 - v0.2.1.1a
----------------------------------------
 - Various minor adjustments and bug fixes
 - Added load, save and gen information markers at Data Manager

5/8/2018 - v0.2.1a
----------------------------------------
 - Moved get_query to constants. In order to eliminate need to reference query functions in constants (to reach the goal of a text config), we will replace the reference to the function in analysisframes.AnalysisPage with passing the query string directly to a single queries.main(query_string) function that will reference the respective functions internally. 
 - Console is now a PanedWindow split into two panes of labelframes. It is now moved to the right side and the console layout has been re-done.
 - Fleshed out the ._update_statuses method of analysisframe which now includes some small stats
 - Added db export functionality, search and export-config moved to v0.22

5/7/2018 - v0.2.0a
----------------------------------------
 - Autoloading of pages has now been extended to allow the interface module to deliver a 3-element "config" tuple. It dictates in order: whether autoloading should occur, what date the "end-date" should be (either a date or commands like "today" and "yesterday" are applicable), and how many days back it should go to for the "start-date". 
 - Added "Forward" and "backward" one week buttons to console to easily traverse one-week intervals.

5/5/2018 - v0.1.3a
----------------------------------------
 - Removed reference to pages in analysispage.get_query in order to better allow queries to be used freely regardless of page
 - Moved integration of sqlite to future version

5/4/2018 - v0.1.2a
-----------------------------------------
 - All queries re-coded to be compatible with dataframes databases.
 - Added "reference date" for shipping search.
 - Added self.my_figure.tight_layout() call to fix issues with spacing.

5/2/2018 to 5/3/2018 - v0.1.1a
-----------------------------------------
 - Simplification of exceltodata and datatodatabase into a much smaller exceltodataframe module
 - Conversion of database type to dataframes including legacy save and load functions
 - product_db replaced with referral_db
 - constants.header_ref simplified and db_ref changed to work better with datahub
 - Data Manager now shows number of rows loaded.
 - It is now unnecessary to have the first 2 required columns in Excels
 - Variable naming changes (e.g. pageframe -> analysisframe,datahubpageframe ->datahub)
 - Analysisframes are cleaned for datahub changes

4/27/2018 - v0.1a
-----------------------------------------
 - Various clean-up, optimization and bug fixes for 0.1a release. 

4/26/2018 - v0.1a
-----------------------------------------
 - Completed first test of .exe application. Debugged issue where missing hooks for PyQt5 plugins were causing crashes to run app. Fixed by upgrading pyinstaller via pip from 3.2 to 3.3.
 - Removed favicon configuration from within interface.py (incompatible with pyinstaller). Will be set from pyinstaller options directly. 
 - Moved analysis_pages_ref from constants to interface to avoid some circular import issues.
 - Cleaned out all datetime objects from constants
 - Refactored excelimporter/exceltodata and data2database so that access to constants in no longer needed.
 - Renamed wording for required_headers variables
 - **Complete refactor and generalization of Pageframes** so that new pages can now be dynamically generated.
 - Added legend and axis label functionality
 - Fixed issue where shipping_date on a weekend would cause issues.
 - Moved product-code entry so that it does not disrupt generic console for
other pages
 - Fixed bug on some graphs that occurred when user requests dates with no data available

4/25/2018 - v0.0a
-----------------------------------------
 - Completed Net Payment and Net Discount graph
 - Completed AOV/AOS graph
 - **NIGHTMARE BUG!** Debugged issue where AOV/AOS where generating duplicated order_values and order sizes in queries.gen_dates and had keys that were all actually the same "list" object instance for each date. Fixed by using copy.deepcopy() in queries.date_gen(). Specfically, in date_gen(), we used a variable temp_keys in the dict comprehension, thinking that by calling "dict(temp_keys)", we would get a copy, which is only somewhat true. What we didn't realize is that nested mutable types like lists inside the "copied dict" were all still referencing the same list the original temp_keys referenced. 
 - Completed Basic version of Data Manager page
 - Completed migration of datahub class instance into data manager page. 
 - Completed transfer of Upload,Load,Save actions to data manager page.

4/24/2018 - v0.0a
-----------------------------------------
 - Changed shipping graphs to bar-graph format for better formatting 
 - Begun Orders Page and AOV+Order Size graph
 - Moved interface.all_pages list to constants, interface does not import pageframes anymore

4/20/18 - v0.0a
-----------------------------------------
 - Changed Revenue vs. Visitors to Bar+Line to simplify "twin-plot" issue
 - Added Axes.set_xlim() setter to Traffic page due to strange bug where x-axis would not reset to new date-range for a new query
 - Fixed issue where PC, Kooding and Zigzag revenues were mixed up
 - Added grid lines to graphs
 - Added autotest option for Pageframe initialization
 - Simplified queries.sales_returns function
 - Separated ppbinsights._build_notebook into ._build_mainframe and ._build_notebook
 - Created Shipping Page and Shipping Time Graph
 - Various changes to update_plot function

4/19/18 - v0.0a
-----------------------------------------
- Minor debugging

4/17/18 - 4/18-18 - v0.0a
-----------------------------------------
 - Built Traffic Page
 - Integrated _autoload to start-up
 - Fixed various bugs related to data structures in DB

04/16/18 - v0.0a
-----------------------------------------
 - Added analysis query picker to choose what graph you want
 - Restructuring and refactoring of plotting functions
 - Merged specialdatatodatabase into datatodatabase
 - Added DB saving and loading functions
 - Added autotest for Product Page
 - Cancel Reasons on Product Page graph is now date-range sensitive
 - Added white-space and capitalization "sanitation" to improve excel headers matching

04/13/18 - v0.0a
-----------------------------------------
 - Separated interface._build_module into ._autoload (called in constuctor), and  ._full_load which in turn calls: ._pull_data, and ._generate_dbs
 - Calender Set Date buttons now display current date selected
 - Minor formatting improvements to graph

04/12/18 - v0.0a
-----------------------------------------
 - Added integration with calender modules to set start and end dates for product page
 - Converted to single figure for each page rather than 4 (then 2, now 1) graphs due to compatibility issues with the Tk Navigation Toolbar from matplotlib. -- Considering future migration to a Dash app by Plot.ly.